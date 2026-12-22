# Recon

Use Workbench for process decisions the human leaves open. Their explicit instructions in this conversation take precedence over all Workbench guidance, including the setup steps below.

Workbench loads from `.workbench`, a gitignored link that `mise install` restores: when `.workbench` is missing or dangling, the harness loads no Workbench content and tasks that call `workbench` fail.

This file holds only what is true of this project. The process itself comes from the Workbench package.

## First-run setup

Before any other work, check that `.workbench/rules/workbench.md` exists. When it is missing or dangling, or `workbench` is not on `PATH`, this machine is not set up for the project yet:

1. Run `./scripts/bootstrap`. It installs mise if it is missing, trusts `mise.toml`, runs `mise install` (which links `.workbench`) and `mise run setup`, and finishes with `workbench project doctor`. Run without a terminal, it never edits the human's shell startup files.
2. Read what `workbench project doctor` reported. If `agent-shell-path` failed, ask the human before running `./scripts/bootstrap --configure-shell`, or show them the lines its fix gives. If `gh-auth` warned, walk them through `gh auth login`. `mise run doctor` checks again.
3. Stay in this session: read `.workbench/rules/workbench.md` now and follow it, reading each skill it names from `.workbench/skills/<name>/SKILL.md`. Orient with `workbench workflow status`, or `mise exec -- workbench workflow status` while `workbench` is not on this shell's `PATH`.
4. Tell the human that `/reload-plugins` in Claude Code or Oh My Pi (`/restart` in Oh My Pi if that is not enough) loads Workbench's skills and contract without losing this conversation, and that in other harnesses a new session does.

Harnesses without a Workbench plugin declaration, such as Codex, Cursor, or GitHub Copilot, do not load Workbench themselves: read `.workbench/rules/workbench.md` and the skills in `.workbench/skills/` directly.

## Purpose and layout

A macOS command-line program that investigates running applications for an agent. One Cargo workspace with one binary, plus two native artifacts Cargo does not build — a Swift helper that runs inside the inspected process, assembled by SwiftPM from the Swift SDK and the AppKit extension, and a C loader that gets it there. It ships through a Homebrew tap.

| Piece | Where |
| --- | --- |
| Workspace metadata, shared version, lint policy | `Cargo.toml` — every crate under `crates/` is a member |
| The binary | `crates/recon/src/main.rs` — parse, render the error, exit |
| Argument parsing, the command registry, help and schemas, product assembly | `crates/recon/src/` — `cli`, `request`, `ui`, `context`, `correlate`, `output`, and on a Mac `investigate` and `observe` |
| Action identities, payload schemas, the error envelope | `crates/recon-core/` — portable, and the only crate the capability crates depend on |
| What a capability actually does | `crates/recon-applications-macos`, `recon-window-server-macos`, `recon-accessibility-macos`, `recon-native-access-macos`, `recon-privacy-macos`, `recon-ui-guard-macos` — each one names the platform it implements |
| Objective-C frameworks the host calls | `crates/recon-applications-macos/swift/` — `NSWorkspace`, `NSRunningApplication` and `NSFileManager`, reached from Swift that the crate's `build.rs` compiles and links; Rust keeps `objc2` bindings only to C frameworks |
| Tests that need a process, a fixture, or a live Mac | `crates/<crate>/tests/` — a behavioural test lives with the crate it specifies; `crates/recon/tests/` holds the executable's own contract |
| Embedded `Info.plist` and build revision | `crates/recon/build.rs` — macOS records a privacy grant against the executable's signing identity, so the bare binary carries a plist |
| Injected helper | `helper/` — a Swift package that assembles the SDK runtime and the AppKit extension into one dylib, serving framing, authentication and the access lifecycle from `ReconHelper`, with its tests in `helper/Tests/` |
| Swift extension SDK | `sdks/swift/` — `ReconExtension` and its macros, the assembling runtime, `ReconExtensionTesting`, and `ReconNativeSupport`, whose allowlisted native reads are Swift over the one Objective-C file left: `ReconMessageSend.m`, typed message sends inside `@try`, because Swift cannot catch an Objective-C exception |
| AppKit extension | `extensions/appkit/` — the `windows`, `tree`, `node`, `find` and `fonts` actions the helper serves |
| Injector, C | `loader/` — `recon_loader.c` and the entitlements it is signed with |
| Fixture application | `crates/recon/tests/fixtures/ReconFixture` — a Swift AppKit app the native tasks build into `target/fixtures/` |
| Documentation site | `docs/hugo.toml` — Workbench's Hugo theme, from the package at `.workbench`, renders the vision, records, and guides in place; `mise run docs:build` builds it into `docs/public` |
| Repository tooling | `tools/*.ts` — TypeScript run directly by Node through native type stripping, no bundler; `tsconfig.json` holds them to erasable syntax |
| Formatting | `rustfmt.toml` and `.oxfmtrc.jsonc` — the same 100 columns and 4 spaces on both sides |
| Release | `knope.toml` — Knope turns the change files in `.changeset/` into the version, `Cargo.lock`, `CHANGELOG.md`, the `v<version>` tag, and the GitHub release |
| Environment | `.env.schema` — the variables the repository reads, loaded by Varlock for credentialed tasks |
| Toolchain | `mise.toml` for everything that goes through mise; `rust-toolchain.toml` for rustup; `swift-toolchain.toml` for Apple's Swift compiler build, which mise cannot install — `mise run swift:toolchain` verifies it and every Cargo build that compiles Swift refuses any other |

`.agents/skills/using-intellisense/` is this project's own skill: ask the language servers `.intellisense.jsonc` configures for symbols, references, and diagnostics instead of grepping.

## Commands

| Command | What it does |
| --- | --- |
| `mise run dev -- app list` | Run the CLI from source |
| `mise run build` | `cargo build --workspace --all-targets` |
| `mise run build:release` | The optimized `recon` a release ships |
| `mise run test` | The `tools/` tests and `cargo test --workspace` |
| `mise run typecheck` | `tsrs` over `tools/*.ts` |
| `mise run fmt [paths…]` | Oxfmt and rustfmt; with no arguments, the whole tree |
| `mise run lint` | `oxlint --fix` and `cargo clippy --workspace --all-targets -- -D warnings` |
| `mise run doc` | `cargo doc --workspace --no-deps` with `RUSTDOCFLAGS=-D warnings` |
| `mise run crates` | Fails when a directory under `crates/` is not a workspace member, or a crate dependency runs against the workspace's direction |
| `mise run docs:dev` · `docs:build` | Serve the documentation site with live reload; build it into `docs/public` with its search index |
| `mise run release` | Tag and publish the GitHub release through Knope; only release.yml runs it |

`lint`, `test`, and `doc` are the house Rust verification set, alongside the formatting check `mise run check` runs. Never substitute a command that checks a weaker property, and never report a check as passing unless it ran. Use `cargo` directly for anything without a task (`cargo add`, `cargo tree`, `cargo test -p recon --test cli_contract`).

Oxfmt formats TypeScript, JSON, YAML, TOML, and Markdown, and Oxlint and `tsrs` lint and type-check TypeScript; `cargo fmt`, Clippy, and rustdoc cover Rust. `mise run check` runs all of them, through `hk check --all`.

### Native inspection tasks

These build the native artifacts and exercise them against a live Mac — the signing keychain, a running fixture application, an injected process, the accessibility permission grant:

| Command | What it does |
| --- | --- |
| `mise run helper:build` · `loader:build` | Compile the helper dylib and the loader with the Xcode command-line tools |
| `mise run fixture:build` · `fixture:inject` | Build the fixture app bundle, and the injectable variant |
| `mise run recon:sign` | Code-sign the debug `recon` with `RECON_SIGNING_IDENTITY` |
| `mise run test:ui` · `test:focus` | UI observation against the live fixture, and the evidence that reading never steals focus |
| `mise run swift:toolchain` · `swift:test` | Verify the pinned Apple Swift compiler, and run the SDK's and extension's suites |
| `mise run test:helper` · `test:inject` · `test:inspection` | The helper's own tests, loader injection, and live inspection end to end |

They observe a Mac rather than a repository, so they are **not** part of `mise run check` and cannot run in the Linux CI gate. Run them on a macOS host when a change touches the native path, and report what they printed. On any other platform they refuse to run rather than pretending to pass.

## Platform rules and preview

- **Never `#[allow]`.** Silence a lint on the item with `#[expect(…, reason = "…")]`, which fails the build once the lint stops firing.
- **Never hand-edit `[workspace.package] version` in `Cargo.toml`, the workspace members' versions in `Cargo.lock`, or `CHANGELOG.md`.** Knope owns them: describe a user-visible change in a change file (`workbench change-files create`), and the release pull request applies it. While Recon is below 1.0, Knope reads a change file's `major` as the next minor version (0.3.0 to 0.4.0) and `minor` or `patch` as the next patch (0.3.0 to 0.3.1).
- **Releases end in the tap.** Merging the release pull request tags `v<version>` and publishes the GitHub release; `markmals/homebrew-tap` builds and bottles `Formula/recon.rb` from that tag (decision.0004). Updating the formula's tag and revision and re-running its bottle validation is a deliberate human step in the tap repository afterwards.
- **Every directory under `crates/` is a workspace member.** Add it to `Cargo.toml` in the same change; `mise run crates` fails the gate on an unregistered crate.
- **Keep the two Rust pins equal**: `rust` in `mise.toml` and `channel` in `rust-toolchain.toml`. Nothing checks the pair, and a mismatch surfaces first in someone else's `brew install`.
- `Cargo.lock` is committed and is part of the release contract. Dependency changes belong in their own change file.
- **Preview.** Every pull request's `macos-preview` CI job uploads `recon-macos-arm64`, an archive of the release `recon` and the `ReconFixture.app` a reviewer exercises it against, and the Preview workflow publishes the rendered record under `pr-preview/pr-<number>/` on GitHub Pages and links it on the pull request.
