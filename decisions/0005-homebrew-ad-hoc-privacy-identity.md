---
id: decision.0005
title: Homebrew Builds Keep Recon's Ad-Hoc Privacy Identity
status: accepted
---

# Homebrew Builds Keep Recon's Ad-Hoc Privacy Identity

Established at the owner's direction on 2026-10-29, without a proposal.

## Summary

Recon retains its executable-owned `me.malstrom.recon` privacy identity. Homebrew source and bottle builds remain ad-hoc signed, so users grant Accessibility and Screen Recording to each installed build; local Developer ID signing remains optional for preserving grants across in-place development rebuilds.

## Context

Decision 0002 established that privacy grants belong to Recon rather than its launcher, and deferred CI signing until a distribution channel existed. Homebrew now supplies that channel, but its formula and bottle builds do not have Mark's Developer ID private key. Putting that credential into the personal tap's CI would broaden access to a signing identity for every formula build, while a Developer-ID-signed prebuilt archive would bypass the requested plain source-formula and bottle workflow. Recon still needs a stable bundle identifier, observable permission state, and an explicit account of when grants survive replacement.

## Decision

- Recon's privacy identifier remains `me.malstrom.recon`, under Mark's `me.malstrom.*` namespace for `malstrom.me`. `recon` ships as a bare executable, not an application bundle. It embeds an Info.plist in its `__TEXT,__info_plist` section with that `CFBundleIdentifier` and the `CFBundleName` `recon`, and its code-signing identifier is the same string.
- A command re-executes when its result depends on Recon's own privacy identity, whether because it needs a permission or because it reports Recon's permission state. Other commands do not re-execute. If macOS reports another process as responsible, `recon` re-executes itself once with the private responsibility-disclaim spawn attribute and passes on its arguments, environment, and standard input. The parent owns both child output streams, drains them concurrently, and withholds them until a successful wait; with successful sink writes, it then forwards each stream's bytes unchanged and preserves the child's exit status. Delivery failures follow proposal 0003's error-ownership rules. The parent forwards the signals that stop a command to the child, and when a signal ends the child, `recon` re-raises it so that it ends the same way.
- A command that needs a permission checks it without prompting, asks macOS to request it when it is missing, and then fails with an error naming the permission, the executable's path, and the System Settings pane. If the re-execution is impossible, such a command fails rather than running under the launcher's permissions. No command uses the launcher's grants as a fallback.
- A command may report permission state without requesting it. `recon context` reports identity, signing, and preflight permission state: it checks each permission with preflight calls only (`CGPreflightScreenCaptureAccess` and `AXIsProcessTrusted`) and succeeds whether or not a permission is held. An identity failure before spawning produces a report with `responsibleForSelf: false` and unknown grants; other commands fail rather than using the launcher's permissions. A genuine wait failure after spawning is fatal for every command, including `context`: the parent discards child output and emits only one `IDENTITY_UNAVAILABLE` error with stage `wait`, exit 1, and empty standard output. No fallback context report follows a post-spawn wait failure.
- Recon never writes to the TCC database or works around a missing grant.

Homebrew builds and bottles use the ad-hoc signatures produced by the build. The formula does not request a Developer ID credential, notarize a separate archive, or alter TCC state. Users grant Screen Recording and Accessibility to the installed `recon` executable and repeat the grants when an upgrade or reinstall changes its ad-hoc code hash or versioned Cellar path. `recon context` is the non-interactive way to inspect the current installation's grants and signing facts.

A developer may still sign a stable local executable with a Developer ID Application identity and the identifier `me.malstrom.recon`, using `RECON_SIGNING_IDENTITY=… mise run recon:sign`, to preserve grants across in-place rebuilds at that path. This optional development arrangement is not a requirement for Homebrew installation.

## Rationale

The existing privacy model depends on a consistent executable identity, not on a particular signing certificate. Ad-hoc Homebrew builds preserve that model and the requested bottle supply chain without distributing a private key or maintaining a second binary artifact. Making re-granting explicit avoids presenting an ad-hoc bottle as though it had the upgrade continuity of a Developer-ID-signed installation.

## Alternatives considered

- Store a Developer ID private key in tap CI — grants a repository-wide release workflow access to a long-lived signing credential solely to preserve local privacy grants.
- Publish a separately signed and optionally notarized binary archive — preserves grants more effectively but replaces the requested source-built formula and CI bottle path with a second release system.
- Keep requiring every user to sign Recon locally with Developer ID — excludes users without a paid signing identity and makes the canonical installation harder without improving observation behavior.
- Return privacy grants to the launching terminal — avoids Recon-owned signing concerns but makes results depend on the launcher, which decision 0002 rejected.

## Consequences

### Good

- Homebrew installation needs no signing certificate or new credential in CI.
- Recon keeps the same bundle identifier, responsible-process behavior, permission errors, and read-only `context` report across installation methods.
- The formula and bottles exercise the same native artifacts users receive.
- Developers who need stable grants across repeated local builds retain the existing Developer ID signing task.

### Bad

- Homebrew upgrades and replaced bottles can require fresh Accessibility and Screen Recording grants.
- Moving between a Homebrew installation and a development copy creates separate privacy clients and grant state.
- Recon continues to depend on private responsibility-disclaim and code-signing-query interfaces.
- macOS 15 and later can still periodically request Screen Recording reconfirmation independently of Recon's release mechanism.

## Revision history

| Date | Change | Authority |
| --- | --- | --- |
| 2026-10-29 | Preserved Recon's privacy identity while accepting ad-hoc Homebrew builds and their re-granting cost. | user.2026-10-29 |
| 2026-12-04 | Stated the identity, re-execution, permission, `context`, and TCC clauses decision.0002 held, and retired decision.0002. | Owner direction |
