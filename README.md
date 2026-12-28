# Recon

Recon is an agent-facing reverse-engineering workbench for understanding software from the evidence available: binaries and recovered code, live object and view hierarchies, web documents and styles, network activity, packaged resources, and platform APIs. Controlled experiments and comparison with independent implementations are workflows within that scope. The [vision and capability map](VISION.md) separate that direction from what works today.

The `recon` CLI runs on macOS. It discovers, inspects, and launches application bundles; lists a running application's windows, reads its accessibility tree, and captures window screenshots without taking focus; and, on Apple silicon with macOS 26 or 27, opens an explicit, process-bound inspection session to read AppKit windows, views, cells, layers, layout, and fonts, then correlate them with the accessibility tree. Built-in help, per-command schemas, typed JSON errors, and execution-context reports make each operation discoverable. Binary analysis, runtime object inspection, web and Electron inspection, network capture, resource extraction, private-API discovery, iOS targets, and the experiment and verification loop are future work.

## Install Recon

Install the official release from the personal Homebrew tap:

```sh
brew install markmals/tap/recon
```

Homebrew installs the CLI and its matched native inspection artifacts. Subsequent upgrades use `brew upgrade recon`.

## Investigate a macOS application

```sh
recon app list
recon app inspect /System/Applications/Calculator.app
recon app launch /System/Applications/Calculator.app
```

`list` and `inspect` leave foreground focus alone; `launch` can activate Calculator. For target selection, JSON fields, and discovery limits, see the [macOS application investigation guide](guides/macos-application-investigation.md). Pull requests also provide an arm64 macOS executable archive from the `macos-preview` CI job for previewing the current branch.

## Work on the project

After cloning, run the bootstrap script, then see where the work stands and run the gate:

```sh
./scripts/bootstrap
mise run status
mise run check
```

`./scripts/bootstrap` installs [Mise](https://mise.jdx.dev) if it is missing, which provisions every other pinned tool — Rust, Node, pnpm, Beads, hk, Knope, Varlock, Hugo, and the Workbench package. It then trusts `mise.toml` and runs `mise install`, which installs the toolchains and links `.workbench` to the pinned Workbench release. Next it runs `mise run setup`, which installs dependencies, restores this machine's Beads replica, and installs the git hooks. Last, it checks the machine with `workbench project doctor`. At a terminal it asks before adding Mise to your shell's startup files. It is safe to run again, and `mise run doctor` repeats the check. A Homebrew source build reads `rust-toolchain.toml` through Rustup instead; the two pin the same Rust version.

`mise run status` reports the current branch, pull request, proposal, and next process phase. `bd ready` lists tracked work. The project facts in [AGENTS.md](AGENTS.md) and the [Workbench](https://github.com/markmals/workbench) process the harness loads from `.workbench` govern proposals, implementation, review, and approval. A feature that chooses new behavior needs an approved proposal before code. The supplied brief informs the vision but is not an approval to implement every capability at once.

`mise run check` is the gate: formatting, linting, type checks, crate membership, the tooling and Rust test suites, rustdoc, record validation, and the documentation build. When a crate is added under `crates/`, register it in `Cargo.toml`; an unregistered crate fails `mise run crates`. Clippy and rustdoc warnings fail the gate too. `mise run docs:dev` serves the project record locally; the docs preview workflow previews that record, while the `macos-preview` CI job supplies the executable.

`mise tasks` lists everything, including the native inspection tasks — `fixture:build`, `helper:build`, `loader:build`, `recon:sign`, `test:ui`, `test:focus`, `test:inject`, `test:helper`, `test:inspection`. They drive a live Mac, so they run only on macOS and stay out of `mise run check`.

The tooling tests build `recon` once in `target/tools` and use the executable path reported by Cargo, including when `CARGO_BUILD_TARGET` or `build.target` is configured. Their build does not replace the executable used by the Rust tests.

The indexed-discovery and foreground-preservation integration tests use a 20-second deadline because they read the live macOS application catalogue.

### IntelliSense

The repository's `.intellisense.jsonc` configures Rust, TypeScript/JavaScript, Swift, JSON/JSONC, YAML, TOML, and Markdown language servers. Agents use the [using-intellisense skill](.agents/skills/using-intellisense/SKILL.md) for semantic queries and refactor previews.

Intellisense 0.2 or newer treats the `servers` map as the exact selection. The Rust, Swift, and TypeScript entries inherit preset filetypes; TypeScript overrides its preset's command to run the project's native LSP. The configuration file and repository boundary determine the workspace root, including invocations from `tools/`. Each selected server participates in workspace-wide commands when handled files are present, including the standalone Swift fixture and Markdown files without separate manifests.

The configuration references the checked-in `.intellisense.schema.json` for offline editor validation and completion. Refresh it after a CLI upgrade with `intellisense schema config | jq .result > .intellisense.schema.json`. The checked-in skill is synchronized from Intellisense's canonical `skills/using-intellisense/` directory.

Install the `intellisense` CLI, then install any missing servers:

```sh
mise use --global rust-analyzer@latest npm:vscode-langservers-extracted@latest npm:yaml-language-server@latest marksman@latest taplo@latest
```

Globally selected Mise servers run through `mise exec`. If Rustup's `rust-analyzer` proxy is first on that environment's `PATH`, install the component for the active Mise Rust toolchain with `mise exec -- rustup component add rust-analyzer`. TypeScript uses the language server of this project's `tsrs` dependency (`tsrs --lsp --stdio`); run `mise run setup` first. Swift uses `xcrun sourcekit-lsp` from the Xcode command-line tools on macOS.

Review the project commands before trusting them:

```sh
intellisense config show
intellisense config validate
intellisense --trust-project server list
intellisense --trust-project capabilities --file crates/recon/src/lib.rs
intellisense --trust-project find buildFixture --file tools/build-fixture.ts
intellisense --trust-project capabilities
intellisense --trust-project find Recon
```

Pass `--trust-project` on server-backed commands after reviewing the configuration. Language-server diagnostics supplement `mise run check`. TOML and YAML use pushed diagnostics, which cannot establish complete coverage; Markdown may provide no diagnostic reports. Read each server's coverage and limitations when `intellisense check` exits 3, even when no errors are observed.
