---
id: guide.macos-ui-observation
title: Observe macOS Application UI
---

# Observe macOS Application UI

## What it does

Recon can report the windows of a running macOS application, read that application's accessibility tree, and save one window's current pixels to a PNG file. The commands are `recon ui windows`, `recon ui ax tree`, and `recon ui screenshot`. Each one observes an application that is already running and leaves it exactly where it was: it never activates the app, changes the key window or keyboard focus, moves the pointer, clicks, types, opens a menu, performs an accessibility action, or writes an accessibility attribute. None of them launches anything; `recon ui` against a stopped app is an error, and opening an app remains the job of `recon app launch`. When part of a result cannot be read, Recon says so through an error, a truncation marker, or a failed node rather than returning a result that looks complete.

Observation requires two macOS privacy permissions, and they belong to the `recon` executable rather than to the terminal, editor, or agent harness that ran it. A command therefore behaves the same under every launcher.

Every failure is one JSON error object printed on a single line to standard error: a stable `code`, a human `message`, a `retryable` flag, the resolved `command`, and `details` carrying the values you need to recover. Branch on `code` rather than on the sentence. Run `recon --help` to learn the commands, `recon schema ui ax tree` for one command's arguments, output schema, and error codes, and `recon context` to see which permissions and private interfaces this installation holds without observing any application. The [CLI contract guide](cli-contract.md) explains orientation, `recon schema`, `recon context`, and how to read an error object.

`recon ui ax tree` reads the accessibility representation an application exposes. It does not enumerate actual `NSView`, `NSCell`, or `CALayer` objects, recover SwiftUI's view graph, or inspect DOM nodes and CSS rules. Those are separate future capabilities in the [vision](../VISION.md); an accessibility role is not a runtime class name.

Its precise contract is specified in [macOS UI Observation](../proposals/0002-macos-ui-observation.md), [Agent-Facing CLI Contract](../proposals/0003-agent-facing-cli-contract.md), and [Selective Observation Output](../proposals/0004-selective-observation-output.md).

## How to use it

### Grant `recon` permission

`ui` commands work on macOS only. On any other host they fail with `UNSUPPORTED_HOST`, whose `details` name the host you are on and the hosts the command supports, and exit with a nonzero status.

Install Recon at the path where you intend to keep it before granting anything, because macOS records a permission grant against an executable at a location. Homebrew source builds and bottles are ad-hoc signed. Their designated requirement is the code hash, so an upgrade or replacement with a different build needs fresh grants; Homebrew's versioned Cellar path also changes between releases. Run `recon context` to inspect the current installation's signing facts and grants without requesting a grant.

Grant the permissions to the installed `recon`. Run a `ui` command, let macOS show its prompt, then open System Settings and enable `recon` in Privacy & Security → Screen & System Audio Recording and in Privacy & Security → Accessibility. Both lists show the executable as "recon", from the Info.plist embedded in it.

Which permission a command needs depends on what it reads. `recon ui windows` needs Screen Recording, because macOS withholds other processes' window titles without it, and it reads no accessibility data at all. `recon ui ax tree` needs Accessibility. `recon ui screenshot` needs Screen Recording to capture pixels, and it needs Accessibility as well whenever you omit `--window`, because the default window is the one the application reports as its main window through Accessibility.

When a needed permission is missing, Recon asks macOS to request it. macOS may show its prompt, and will stay silent if you denied the permission earlier. Recon then exits with a nonzero status and fails with `PERMISSION_DENIED`. Its `message` names the missing permissions and the executable; `details` carries the same facts as data. `details.permissions` holds one entry per missing permission, each with a `permission` of `screen-recording` or `accessibility` and the `settingsPane` that grants it. `details.executablePath` is the absolute path of the running executable, which is what macOS records a grant against. `details.adHocSigned` says whether this build is ad-hoc signed.

If required permissions are missing, each appears in `details.permissions`. When `adHocSigned` is `true`, macOS forgets the grant whenever the executable is rebuilt or replaced. For a stable development copy instead, you can sign it with your own Developer ID Application identity and Recon's identifier:

```sh
codesign --force --sign "Developer ID Application: <Your Name> (<TEAMID>)" --identifier me.malstrom.recon /path/to/recon
```

A later build signed the same way and written over the same path keeps the permissions you granted. Moving or copying the executable still breaks this: the copy at the new path is a different client to macOS and holds no grant until you grant it again.

Since macOS 15, macOS periodically asks you to reconfirm screen-recording permission. Expect that to interrupt long unattended runs.

Every `ui` command first makes sure `recon` is responsible for its own privacy requests. If it is not, `recon` re-executes itself once with the same arguments, environment, and standard input. The parent drains both child output streams concurrently and withholds them until a successful wait, then forwards their bytes unchanged and exits with the child's status. A genuine wait failure discards child output and produces only one `IDENTITY_UNAVAILABLE` error with `details.stage: "wait"`, exit 1, and empty standard output. Stopping `recon` with SIGHUP, SIGINT, SIGQUIT, or SIGTERM stops the re-executed child too, and a child ended by a signal ends `recon` with the same signal. A signal your launcher ignores, as `nohup` ignores SIGHUP, stays ignored by both. Other identity failures also report `IDENTITY_UNAVAILABLE` with the failed stage, rather than quietly using the launcher's permissions. The `app` commands need no permission and never re-execute.

Working on Recon itself, build and sign a local copy in one step:

```sh
RECON_SIGNING_IDENTITY="Developer ID Application: <Your Name> (<TEAMID>)" mise run recon:sign
```

The task builds the release executable, signs it at `target/signed/recon`, and fails outright when `RECON_SIGNING_IDENTITY` is unset rather than leaving you an ad-hoc binary that appears to work.

Once `target/signed/recon` holds both permissions, `mise run test:ui` with the same variable builds the purpose-built fixture app at `target/fixtures/ReconFixture.app`, re-signs `recon`, and runs the integration tests against the fixture in the background. Those tests check that the frontmost application and the pointer do not change, so leave the keyboard and mouse alone while they run.

### Choose an instance and a window

Every `ui` command takes the same target as `recon app inspect`: an exact displayed name, an exact bundle identifier, or an absolute `.app` path, resolved under the rules in the [macOS application investigation guide](macos-application-investigation.md), including its `NOT_FOUND` and `AMBIGUOUS_TARGET` errors.

Recon then selects one running process of that bundle. A bundle with exactly one running process gives Recon no choice to make. If it has none, the command fails with `NOT_RUNNING`, and `details.application` holds the bundle path. If it has several, Recon refuses to guess and fails with `AMBIGUOUS_INSTANCE`, whose `details.pids` lists every running process so that you can pass one of them as `--pid`. Naming a process that is not an instance of the resolved bundle fails with `NOT_FOUND` and `details.kind: "instance"`, carrying the `pid` you passed and the `runningPids` that would have been accepted.

The windows of that instance are exactly the ones the window server reports as owned by its process ID. Windows that another process owns are not included, even when they look like part of the app. A save or open panel is the usual case: it belongs to a system service's process, so it appears in neither the window list nor the tree of the app that triggered it.

`--window <id>` selects one window by window ID, which you normally read from `recon ui windows`. The window must exist and be owned by the selected instance; otherwise the command fails with `NOT_FOUND` and `details.kind: "window"`, carrying the `windowId` you passed and the `pid` whose windows Recon looked at. Flags may come before or after the target, and passing a flag the command does not take, such as `--window` to `windows`, is a usage error that names the offending flag and exits 2.

### `recon ui windows <target> [--pid <pid>]`

The result is one JSON object. `application` holds the resolved bundle `path` and the observed `pid`. `windows` is an array in the window server's front-to-back order, listing every window the instance owns: on screen and off screen, at any layer, size, and alpha.

Each entry has an `id`, the window ID used by `--window`; a `title`, which is `null` when the window server reports no title or an empty one; a `layer`, the window server's stacking layer for that window; `bounds` with `x`, `y`, `width`, and `height` in global points measured from the top left corner of the main display; `onScreen`; and `alpha`, where 0 is fully transparent and 1 fully opaque.

Read `onScreen: false` carefully. It does not distinguish a window on another Space from a minimized window, a window belonging to a hidden app, or a window that has simply been ordered out.

### `recon ui ax tree <target> [--pid <pid>] [--window <id>] [--depth <n>] [--no-menu-bar]`

Without `--window`, the root of the tree is the application element, and its children are whatever the application reports, typically its menu bar and its windows on the current Space. Windows on other Spaces are usually missing from that list, and Recon does not go looking for them here.

With `--window`, the root is that window's accessibility element. Recon looks for the element in the application's `AXWindows`, then in its `AXMainWindow`, then by constructing elements from private remote tokens for element numbers 0 through 99,999 and matching their window IDs. A window that none of those reaches fails with `NOT_FOUND` and `details.kind: "window-element"`. When the private remote-token interface is absent from this macOS version, the same situation is `INTERFACE_UNAVAILABLE` instead, naming the `interface` and the `symbol` Recon looked for, because nothing you pass can recover it. An application that does not answer one of those requests within two seconds stops the search, and the command fails with `TIMEOUT`, which is retryable and carries the `pid` and `timeoutSeconds`.

The object around the tree is `application` with `path` and `pid`, `windowId` holding the window ID you asked for or `null` when you did not, `truncated`, `narrowed`, and `root`. Those five fields are always present.

A node reports only what the element has. `role`, `subrole`, `title`, `description`, `value`, `identifier`, `enabled`, `focused`, `frame`, `actions`, and `children` come from the attributes `AXRole`, `AXSubrole`, `AXTitle`, `AXDescription`, `AXValue`, `AXIdentifier`, `AXEnabled`, `AXFocused`, `AXPosition` combined with `AXSize`, and `AXChildren`, plus the names of the actions the element advertises — and each field appears only when there is something to report. A missing attribute field means the element does not have that attribute, does not support it, or reports a `value` that is not a string, a number, or a boolean; a missing `actions` means it advertises no action. `children` appears only when the node has child nodes to report, so its absence means Recon emitted none: the markers below say whether that is because the element has no children or because some were left unread. A field that is present but empty or false — `""`, `0`, `false` — is a value the element reported, not an absence. A string `value` longer than 4,096 Unicode scalar values is cut to its first 4,096 and the node gains `"valueTruncated": true`. The `frame` is in the same global points as window bounds and appears only when both position and size are available. Recon lists the actions; it never performs one.

A numeric `value` is omitted when it is NaN or infinity: neither is a JSON number, and Recon never substitutes `null`.

A `frame` is atomic: if any coordinate or dimension is non-finite, the whole field is absent. Finite components are reported unchanged, without range checks, clamping, or normalization. An unavailable optional frame changes neither `narrowed` nor `truncated`.

An element that answered and exposed nothing is `{}`.

Two other node shapes appear in a tree:

- A node Recon has already emitted in this result appears again as `{"role": <role>, "repeated": true}`, or as `{"repeated": true}` when the element reported no role, with no children. Accessibility elements have no durable identity, so this marks a structure that points back at something you have already seen rather than giving you a second copy of it. A repeated node does not make a result incomplete: the element was read, once.
- A node whose request failed carries an `error` and no children: `{"error": "element-unavailable"}` when the element no longer exists, `{"error": "timeout"}` when the request did not complete in time, and `{"error": "read-failed", "axError": <code>}` for any other failure, with the Accessibility error code. An unavailable or failed element does not make a result incomplete; the failure is visible where it happened, and Recon carried on around it. A timeout is different: it ends the read, so a result holding a `timeout` node is always `truncated`.

Reading is bounded in four ways. Recon follows only `AXChildren`, depth first, in the order the application reports them. The root is depth 0, and Recon does not read the children of nodes at depth 64. A result holds at most 25,000 nodes, counting repeated and failed ones, and reading stops there. Each request gets a two-second messaging timeout, and after one request times out Recon reads no further elements and returns the partial tree.

A result says which of two things made it short, and the two are independent.

`truncated` is about what Recon could not finish. Any node whose children were not all read carries `"childrenOmitted": true` — a limit, a timeout, or a child that is not an accessibility element — and `truncated` is `true` whenever some node carries `childrenOmitted` or a timeout ended the read. It invites you to retry or to ask a narrower question.

`narrowed` is about what you asked Recon to skip. A node carries `"depthLimited": true` or `"menuBarExcluded": true` where an option kept Recon from reading further, and `narrowed` is `true` whenever some node carries one of them. It invites you to ask a different question. `truncated: false` with `narrowed: false` means Recon read every element reachable from the root, so the tree is the whole story. `valueTruncated` sets neither: one text value was cut, and every element was still read.

`narrowed` describes the result, not the command. `--depth 64` on a tree six levels deep, and `--no-menu-bar` on an application with no menu bar, both leave `narrowed` false, because nothing was left unread.

#### `--depth <n>`

`<n>` is one or more ASCII decimal digits between 0 and 64 inclusive. A value above 64 is a usage error naming 64 as the maximum, because 64 is the depth Recon never reads past. `--depth 0` is allowed and returns the root alone.

The root is at depth 0, as it is for the limit of 64. Recon reads the attributes and action names of a node at depth `<n>` and does not read its children. A node at that depth whose `AXChildren` has at least one member carries `"depthLimited": true` and no children; a node at that depth with no children carries no marker, because nothing was omitted. Recon does not examine the members at that depth, so a member that is not an accessibility element is part of what you asked to skip rather than a `childrenOmitted`.

`childrenOmitted` is never used for a cut you asked for, and `depthLimited` is never used for a cut Recon made on its own: without `--depth`, a node at depth 64 that has children carries `childrenOmitted` and the result is `truncated`.

The node budget of 25,000 and the two-second messaging timeout still apply within the depth you chose, so a tree can be both `narrowed` and `truncated`. `--depth` applies the same way to an application tree and to a `--window` tree.

#### `--no-menu-bar`

`--no-menu-bar` takes no value and leaves the application's own menu bar unread. It is accepted only by `ui ax tree`, and only without `--window`: a window tree contains no menu bar, so combining them is a usage error rather than a flag that quietly does nothing.

Before traversal Recon reads the application element's `AXMenuBar` attribute, which costs one accessibility request. When that attribute answers with an accessibility element, Recon skips the root's child that is the same element: nothing below it is requested, it is not counted against the node budget, nothing stands in its place among the root's children, the root node carries `"menuBarExcluded": true`, and the result is `narrowed`. Only the root's direct children are compared, so an element equal to the menu bar deeper in the tree is read normally.

When the attribute is absent, unsupported, or answers with something that is not an accessibility element, nothing is excluded, no marker appears, and `narrowed` stays false for this reason: the application has no menu bar to exclude. When that one request does not answer within two seconds, the command fails with `process <pid> did not answer an accessibility request within 2 seconds` rather than returning a tree that still contains the menu bar you excluded. Any other failure of that request ends the command too, naming the failed lookup and the Accessibility error code it returned. Recon never answers `--no-menu-bar` with an unfiltered tree.

The menu bar holding an application's status items is a different element from the one `AXMenuBar` names, so it stays in the tree, as does every window. Excluding the menu bar never removes anything else.

With `--depth 0` the root's children are never listed, so nothing is skipped on the menu bar's account: Recon does not read the `AXMenuBar` attribute, and the root carries only `depthLimited`. At any other depth the two options combine, and each marker still appears only where something was actually left unread: the root carries `menuBarExcluded` when a menu bar was there to skip, a node at the depth you asked for carries `depthLimited` when it had children to omit, and one result can report both kinds of omission. Without the flag, the menu bar is read exactly as it was before.

### `recon ui screenshot <target> [--pid <pid>] [--window <id>] --out <file>`

`--out` is required, and Recon never overwrites. A path that already exists fails with `ALREADY_EXISTS` and `details.path`. A missing parent directory fails with `IO_FAILED`, `details.operation: "resolve-output"`, and `details.reason: "parent-not-a-directory"`. The file is written as PNG whatever extension you give it.

Without `--window`, Recon captures the window the application reports as its main window through Accessibility. An application that reports no main window, which happens for instance when its only window is minimized, makes the command fail with `NOT_FOUND` and `details.kind: "main-window"`; list the windows with `recon ui windows` and pick one with `--window`. An application that does not answer within two seconds makes it fail with `TIMEOUT`.

Capture uses a private SkyLight hardware capture of exactly one window, at that window's backing pixel resolution, with no fallback mechanism. A capture failure writes no file. If the private symbols are missing, the command fails with `INTERFACE_UNAVAILABLE`, naming `window-server-connection` or `skylight-capture` and the symbol behind it. If macOS returns no image, no pixels, a pixel format Recon cannot read, or an image too large to report, or if the capture cannot be encoded as PNG, the command fails with `CAPTURE_FAILED`, whose `details.stage` is `capture`, `pixels`, or `encode` and whose `details.windowId` is the window you asked for; that code is retryable. If writing the PNG itself fails, the command fails with `IO_FAILED` and `details.operation: "write"`, Recon removes the partial file, and if macOS refuses even that, `details.partialFile` names the file left behind.

On success the object holds `application` with `path` and `pid`; `window` with the `id`, `title`, `bounds`, and `onScreen` of the window as it was at the moment of capture; `image` with the absolute `path` written, the `width` and `height` in pixels, and `uniform`; and `method`, always `"skylight-hardware-capture"`. Pixel dimensions are the window's backing resolution, so on a Retina display they are larger than the point dimensions in `bounds`. `uniform` is `true` when every pixel has the same RGBA value, as in an entirely transparent or entirely black capture; Recon records that fact instead of calling it an error.

What you get is the window server's current content for that window. An application is allowed to stop drawing a window nobody can see, so a capture of an occluded, off-Space, minimized, or hidden window may lag what the application would draw if the window were visible. `onScreen` is in the output to help you judge how much to trust the image.

## Worked example

The built-in Calculator is a safe subject. Start it in the background, which leaves whatever you are using frontmost:

```sh
open -g /System/Applications/Calculator.app
```

List its windows:

```sh
recon ui windows /System/Applications/Calculator.app
```

The result names the bundle path and the process ID, then the windows the window server attributes to that process. More than one entry is normal, since apps own windows that nobody would point at, so read the titles, bounds, and `onScreen` flags instead of assuming the first entry is the calculator itself. Take the `id` of the window you want and use it below as `<id>`.

Read that window's accessibility tree:

```sh
recon ui ax tree /System/Applications/Calculator.app --window <id>
```

`windowId` echoes `<id>`, and `root` is the window element, with the buttons and display of the calculator below it as nodes carrying roles, titles, frames, and the action names each element advertises. Recon reads those names; it presses nothing. Drop `--window` to get the application element instead, with Calculator's menu bar and its windows on the current Space.

Capture the same window:

```sh
recon ui screenshot /System/Applications/Calculator.app --window <id> --out calculator.png
```

The result reports the absolute path of the PNG, its pixel width and height, and whether the image is uniform. Omit `--window` to capture Calculator's main window instead, which also needs Accessibility. Calculator stays in the background through all three commands, the frontmost application does not change, and the pointer does not move.

## Limits and edge cases

- A window ID is valid only while that window exists in the current login session, and a process ID only while the process runs, after which macOS may reuse it. Treat both as short-lived and resolve them again rather than storing them.
- Accessibility elements have no durable identity. A node is identified only by its position inside one tree result, and `identifier` is filled in only when the application's developer assigned one.
- A window on another Space is usually absent from an application-level tree. It stays reachable through `--window`, and its screenshot works, but an accessibility window whose private element number exceeds 99,999 cannot be reached at all.
- An app often owns windows that no person perceives as windows, such as untitled menu-bar-sized ones, and may own invisible windows with alpha 0. `recon ui windows` lists them because the window server reports them.
- Capturing a minimized window can fail repeatedly once its content has changed, with `CAPTURE_FAILED` at stage `capture` and no file written.
- SkyLight capture and the private accessibility interfaces behind `--window` have been verified only on macOS 26.6.2 (in a virtual machine) and macOS 27.0.1 on Apple silicon. A macOS update can remove them; Recon then reports the capability as unavailable rather than crashing or returning misleading data.
- Reading a closed menu can make an application run its own menu-update code. Recon does not open menus, and no visible change was observed from reading them.
- Every failure, including a missing permission, an ambiguous instance, an unowned window, and an existing `--out` path, prints one JSON error object to standard error, exits with a nonzero status, and prints no success JSON.
- Grants are tied to the executable at its path. Rebuilding an ad-hoc binary, moving a signed one, or running a second copy from another directory all mean granting again in System Settings.
- Adoption is reversible: revoke the two grants in System Settings and run `brew uninstall recon`, or delete a manually installed executable.
