---
id: proposal.0008
title: Persistent Multiplexed Host Session Daemon
authors: [Mark Malstrom, Antigravity]
status: draft
pull-request: https://github.com/markmals/recon/pull/101
issues: []
supersedes: []
---

# Persistent Multiplexed Host Session Daemon

## Summary

Add an explicit local host daemon (`recon daemon`) speaking JSON-RPC 2.0 over an owner-only Unix socket and `--stdio`. It multiplexes host sessions, streams control and workspace events, runs cancellable action batches, enables opt-in CLI routing, and revises `policy.0005` to add an opt-in foreground `drive` mode with human-takeover abort.

## Motivation

Every `recon ui` command today runs as a cold, stateless, one-shot process. On macOS, each privacy-sensitive invocation re-executes itself to disclaim responsibility (`decision.0005`), starts a fresh `recon-ui-guard-macos` watcher thread and run loop, opens and closes a new Unix socket to any resident native helper, coordinates through filesystem lock files, and exits.

That model works for isolated shell commands, but breaks down for interactive, multi-step, and real-time agent harnesses:

- **Per-command startup tax and transient observation.** Paying a double-spawn disclaim, watcher startup, and helper reconnect on every observation or action adds avoidable latency and leaves no persistent process to maintain continuous desktop awareness or emit push events when focus, Spaces, targets, or windows change.
- **No push control plane or race-free cancellation.** Callers cannot subscribe to desktop or session lifecycle events, pipeline a validated batch of actions, or abort in-flight work cleanly when state changes.
- **No foreground collaborative driving with human takeover.** Under `policy.0005`, Recon supports only background non-interrupting actions. While background execution is essential when the person is working elsewhere, interactive desktop-control harnesses (such as OpenAI Skydive, Freefall, and Opensky) also need an explicit, opt-in foreground driving mode where physical user input immediately aborts the active turn.
- **No host-side protocol boundary for inversion of control.** External agents currently pull Recon exclusively via shell invocations. Without a bidirectional, multiplexed host protocol, higher-level adapters—such as a future Agent Client Protocol (ACP) client that inverts control and pushes live observations into an agent while executing its action callbacks—have no persistent host runtime to bind to.

## Domain grounding

### Established context

- **Push-first, decoupled desktop host protocols.** OpenAI’s [Skydive](https://openai.com/index/meet-skydive/) and independent technical analysis of its macOS client show a shift away from pull-only tool calls toward a persistent host that streams desktop state continuously and exchanges explicit computer-use events (`computer.commands` / `computer.command.results`) even while actions execute.
- **Schema-validated bidirectional host/agent contracts.** [`walidboulanouar/freefall`](https://github.com/walidboulanouar/freefall) (`protocol/README.md`, `protocol/freefall-protocol.v1.json`, `app/Sources/FreefallCore/Protocol.swift`) separates the platform-native host from the planner behind a strict JSON Schema (draft 2020-12, `additionalProperties: false`) with capability negotiation at session open, explicit execution modes (`dry-run`, `background`, `drive`, `guide`), target-bound fail-closed privacy (`pid + start_time`), synthetic-event tagging via `kCGEventSourceUserData` so a listen-only event tap distinguishes agent input from physical user input, immediate `computer.input.nack` on user abort (including double-`Esc`), and split per-stage timing telemetry (`clock.report`).
- **Generation-based cancellation and fast/slow dispatch.** [`saadkamal/opensky`](https://github.com/saadkamal/opensky) (`docs/inside-opensky/README.md`, `app/input-guard.js`, `app/realtime.js`, `app/codex.js`) demonstrates why closing a socket or stopping a loop is insufficient for race-free takeover: an in-flight reply or late observation can still arrive after a stop. Opensky increments a monotonic `generation` counter on takeover or stop and checks it across every asynchronous boundary before executing or applying results, caps and validates action batches before execution, watches pointer displacement beyond a small logical-pixel threshold and keyboard activity for takeover, and bridges into `codex app-server --stdio` over bidirectional line-delimited JSON-RPC 2.0.
- **Agent Client Protocol (ACP).** The [Agent Client Protocol](https://agentclientprotocol.com/) standardizes bidirectional line-delimited JSON-RPC 2.0 (non-null string/integer request IDs, no batching, independent ID spaces, `initialize` → `session/new` → `session/prompt` + `session/update` notifications) where an agent calls back into client-hosted capabilities mid-turn.
- **macOS event tapping and peer credentials.** Apple’s `CGEventTapCreate` (`kCGEventTapOptionListenOnly`) observes hardware input without intercepting or delaying delivery when Listen Event access is held, and `kCGEventSourceUserData` tags synthetic `CGEvent`s posted by the host. On macOS Unix domain sockets, `SOL_LOCAL` / `LOCAL_PEERTOKEN` yields the kernel-verified `audit_token_t` (`euid`, `pid`, `pidversion`) of the connected peer.

### Relevant constraints and principles

- **Recon is a host workbench, not an autonomous agent ([VISION.md](../VISION.md)).** Model orchestration, audio/STT pipelines, and prompt loops belong outside Recon. The daemon owns host observation, execution, safety enforcement, and a clean protocol—not an LLM loop.
- **Distinct concepts must stay distinct.** A _host daemon_ (one per socket/stdio process), a _client connection_, a _host session_ (multiplexed mode, generation, subscriptions, and optional target binding), and a _native inspection session_ (`recon ui session open`, an injected helper capability bound to a process incarnation) have separate identities and lifecycles.
- **Background interference and foreground takeover are different states.** In `background` and `observe` modes, Recon disturbing the user is a contract violation (`UI_INTERFERENCE`), whereas physical user input is benign. In `drive` mode, the agent operates the foreground desktop under an explicit exclusive lease, and physical user input is an intentional human takeover (`takeover`) that aborts the active turn cleanly without treating it as a bug.
- **Evidence provenance and honest delivery stay intact.** WindowServer pixels, AX trees, and native AppKit views remain separate evidence sources. Delivered UI actions still report unverified application-level outcomes rather than claiming the target achieved a higher-level goal.

### Quality bar

- One responsibility-disclaim at daemon startup keeps all privacy grants bound to `me.malstrom.recon` across all multiplexed sessions and opt-in CLI calls.
- Owner-only local socket permissions and kernel `LOCAL_PEERTOKEN` verification prevent unauthorized local users from connecting, and strict build/protocol handshakes refuse mismatched builds.
- Every `background` and `observe` operation upholds `policy.0005` with zero regressions to standalone CLI behavior.
- In `drive` mode, at most one session holds the desktop drive lease at a time, physical user takeover cancels an in-flight batch before the next step and rejects stale-generation commands, and no synthetic event is misclassified as physical user input.
- Wire payloads and errors validate against a published JSON Schema 2020-12 contract using Recon’s typed `ErrorCode` enumeration.

### Remaining uncertainty

- Whether `drive` mode’s foreground input should reuse window-addressed `CGEventPostToPid` after explicit activation or post session-level `CGEvent`s (which behave like physical input on non-control regions and Mac Catalyst windows, where [guide.macos-ui-interaction](../guides/macos-ui-interaction.md) notes background-click limits).
- Whether `CGEventTapCreate` listen-only tap in `drive` mode reliably distinguishes Recon-tagged `kCGEventSourceUserData` events from physical HID input across macOS 26 and 27 without dropping or delaying user input under load; live verification against `ReconFixture.app` is required during implementation.
- Exact default socket path, idle timeout policy, takeover pointer threshold, and detached-session semantics (recorded in [Open questions](#open-questions)).

## Existing baseline

Recon already provides the building blocks this daemon coordinates:

- **Privacy identity and disclaim:** `crates/recon-privacy-macos/src/responsibility.rs` implements one-shot self-re-execution with `responsibility_spawnattrs_setdisclaim` under [decision.0005](../decisions/0005-homebrew-ad-hoc-privacy-identity.md), and `crates/recon/src/context.rs` reports signing and preflight grant state without prompting.
- **No-interruption guard:** `crates/recon-ui-guard-macos/src/focus.rs` already samples frontmost application, on-screen window order, active Space, pointer position, and hardware/session input counters at 10 ms intervals while subscribing to workspace activation and Space notifications on a dedicated run loop. Currently it starts fresh per command and sleeps 300 ms after interactions (`guarded_interaction`), rather than running persistently.
- **Local IPC security and native session lifecycle:** `crates/recon-native-access-macos/src/transport.rs`, `session.rs`, and `store.rs` already enforce `0700`/`0600` Unix socket checks, `LOCAL_PEERTOKEN` audit-token inspection, pre-allocation frame caps, incarnation binding (`pid` + `pidversion`), per-incarnation read guards, and explicit `CloseUnconfirmed` reconciliation. Each CLI call currently reconnects per request and relies on disk locks; store records are not yet boot-scoped (tracked separately in Beads `recon-h3u`).
- **Command registry and typed errors:** `crates/recon/src/cli/registry.rs` and `crates/recon-core/src/error.rs` supply a single source of truth for parsing, help, JSON Schema 2020-12 output schemas, and stable `ErrorCode` classification under [policy.0001](../policies/0001-cli-command-and-error-contract.md).
- **Observation and interaction primitives:** `recon-applications-macos`, `recon-window-server-macos`, `recon-accessibility-macos`, `recon-native-access-macos`, and `recon-input-macos` implement all current app, window, AX, screenshot, native view, correlate, click, scroll, and key operations, with [guides/macos-ui-interaction.md](../guides/macos-ui-interaction.md) documenting their current contracts.

What is missing in the baseline is a persistent host process, a client-facing wire protocol, multiplexed host sessions, push event delivery, generation-checked cancellable action batches, and an opt-in foreground `drive` mode with takeover detection.

## Proposed solution

Add a persistent, explicitly managed local host daemon to the `recon` executable (`recon daemon start | stop | status | serve --stdio`) exposing a schema-validated, bidirectional **line-delimited JSON-RPC 2.0 (NDJSON)** protocol over an owner-only Unix domain socket and `--stdio`.

```text
# Start the local host daemon (disclaims privacy responsibility once)
recon daemon start
  → { "pid": 41203, "pidversion": 9182, "socket": "<owner-private-path>", "protocolVersion": 1, "build": "..." }

# Opt-in CLI calls reuse the warm daemon instead of cold-spawning
recon ui windows "Notes" --daemon
  → dispatches over the daemon socket and prints the same JSON contract

# External client / harness multiplexes sessions & subscribes to push events
→ {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":1,"client":{"name":"harness","version":"0.1"}}}
← {"jsonrpc":"2.0","id":1,"result":{"protocolVersion":1,"build":"...","capabilities":{...}}}
→ {"jsonrpc":"2.0","id":2,"method":"session/create","params":{"mode":"drive","subscriptions":["control","workspace","windows"]}}
← {"jsonrpc":"2.0","id":2,"result":{"sessionId":"hs_...","mode":"drive","generation":1,"driveLease":true}}
→ {"jsonrpc":"2.0","id":3,"method":"session/execute","params":{"sessionId":"hs_...","expectedGeneration":1,"actions":[...]}}
← {"jsonrpc":"2.0","method":"session/event","params":{"sessionId":"hs_...","generation":2,"seq":14,"event":{"type":"takeover","reason":"pointer_moved"}}}
← {"jsonrpc":"2.0","id":3,"result":{"generation":2,"aborted":true,"completed":1,"steps":[...],"timing":{...}}}
```

Standalone one-shot `recon` commands remain unchanged by default. Existing `recon ui session` native helper attachments stay distinct from host sessions and are coordinated safely inside the daemon.

## Detailed design

### 1. Affected sources and policy delta

- **[policies/0005-ui-no-interruption.md](../policies/0005-ui-no-interruption.md) (proposed revision):** Retain strict zero-interruption as the invariant for all standalone `recon ui` CLI commands and for all daemon host sessions in `observe`, `dry-run`, and `background` (default) modes. Add one explicit, bounded exception: a daemon host session opened with `mode: "drive"` may activate targets and post foreground input under an exclusive desktop drive lease, provided the daemon continuously monitors physical user input and aborts the active turn immediately on human takeover (pointer movement, keyboard input, or double-`Esc`) without attempting to restore focus or undo completed input.
- **[policies/0001-cli-command-and-error-contract.md](../policies/0001-cli-command-and-error-contract.md) & `crates/recon/src/cli/registry.rs`:** Register the `recon daemon` command group (`start`, `stop`, `status`, `serve`), the opt-in daemon routing option on existing commands, and the new daemon/protocol error codes in the single command registry and `recon schema` output.
- **[decisions/0005-homebrew-ad-hoc-privacy-identity.md](../decisions/0005-homebrew-ad-hoc-privacy-identity.md) & `crates/recon-privacy-macos/src/responsibility.rs`:** Preserve `me.malstrom.recon` executable-owned privacy identity. `recon daemon start` and `recon daemon serve --stdio` perform the single responsibility-disclaim re-execution at daemon startup before binding the socket or accepting protocol traffic, so subsequent daemon-dispatched requests never re-execute. A daemon fails startup cleanly if it cannot become responsible for its own privacy identity.
- **[crates/recon-core/src/error.rs](../crates/recon-core/src/error.rs):** Add typed `ErrorCode` variants needed by the daemon and protocol (see §7), keeping all existing error codes, exit statuses, and retryability semantics unchanged.
- **[crates/recon-ui-guard-macos/src/focus.rs](../crates/recon-ui-guard-macos/src/focus.rs):** Evolve the guard internals so a persistent monitor can run continuously inside the daemon, serving concurrent `background`/`observe` operation scopes while also driving workspace/window change notifications and the `drive`-mode human-takeover listener without breaking the one-shot `guarded` / `guarded_interaction` APIs used by standalone CLI calls.
- **[crates/recon-native-access-macos/src/session.rs](../crates/recon-native-access-macos/src/session.rs) & `store.rs`:** Preserve the helper protocol, incarnation checks, `CloseUnconfirmed` reconciliation, and on-disk `SessionStore` format. When running inside the daemon, native helper sessions are coordinated through the daemon’s serialized per-incarnation execution tracker alongside the existing store, keeping standalone CLI interoperability intact.
- **New current homes required:**
    - A versioned JSON Schema 2020-12 protocol specification (e.g., `protocol/host-daemon.v1.json`) validated by automated contract tests in `mise run check` (analogous to Freefall’s `freefall-protocol.v1.json`).
    - A new user guide `guides/host-daemon.md`, plus targeted updates to `guides/cli-contract.md` and `guides/macos-ui-interaction.md` covering opt-in daemon routing and `drive` mode.

### 2. Daemon lifecycle and CLI surface

All new commands are registered in `crates/recon/src/cli/registry.rs`:

- `recon daemon start [--socket PATH] [--foreground]`:
    - Disclaims privacy responsibility once (`decision.0005`).
    - Verifies or creates the parent directory as mode `0700` owned by the current effective UID, binds the Unix domain socket as mode `0600`, and writes a peer-verifiable owner-only runtime descriptor (PID, `pidversion`, build commit/version, protocol version, socket path).
    - Refuses to overwrite a live socket held by another process (`DAEMON_ALREADY_RUNNING`); cleans up a confirmed stale socket file whose owning process is absent before binding.
    - Emits one JSON object describing the running daemon (PID, `pidversion`, socket path, build revision, protocol version) once listening, then detaches unless `--foreground` is set.
- `recon daemon status [--socket PATH]`:
    - Read-only; never spawns or modifies the daemon. Connects to the socket, verifies `LOCAL_PEERTOKEN` UID ownership, queries daemon status/handshake metadata, and reports running state, PID/`pidversion`, build match against this CLI binary, protocol version, active client/session counts, and whether a `drive` lease is held.
- `recon daemon stop [--socket PATH]`:
    - Requests graceful shutdown over the verified socket. The daemon cancels any active host sessions, releases any `drive` lease, closes client connections cleanly, removes its socket file, and exits. Does **not** silently forge closure of resident native helper sessions; existing native helper records remain explicitly reconcilable via `ui session close`.
- `recon daemon serve --stdio`:
    - Disclaims privacy responsibility once and serves the identical JSON-RPC 2.0 NDJSON protocol to a single client over `stdin`/`stdout` (diagnostics on `stderr`), without binding a Unix socket. Exiting `stdin` EOF cleanly cancels all host sessions owned by that connection and exits.
- **Opt-in CLI routing:**
    - Existing `recon app`, `recon ui`, and `recon context` commands keep their standalone one-shot behavior by default.
    - Passing the opt-in daemon selector (see [Open questions](#open-questions)) dispatches the parsed command request to the running daemon over its Unix socket, verifies build/protocol compatibility, prints the identical JSON response (or typed JSON error on `stderr` with matching exit code), and does not re-execute locally.
    - `recon ui session prepare-host` remains interactive and is never routed through the daemon (`INVALID_ARGUMENT` if combined with daemon routing).

### 3. Transport, security, and framing

- **Unix domain socket security:** Matches `crates/recon-native-access-macos/src/transport.rs`: directory mode `0700`, socket mode `0600`, owner UID check before connect, and kernel `LOCAL_PEERTOKEN` (`audit_token_t`) verification on every accepted connection. Connections from a different UID are closed immediately before reading any frame.
- **Line-delimited JSON-RPC 2.0 (NDJSON):**
    - One UTF-8 JSON object per `\n`-terminated line, with an enforced maximum incoming line size cap (e.g., 1 MiB) checked while reading so a peer cannot force unbounded allocation.
    - Follows ACP’s JSON-RPC 2.0 profile: `"jsonrpc": "2.0"`, request `id` must be a non-null string or integer, JSON-RPC batch arrays are rejected (`-32600` / `INVALID_ARGUMENT`), and client and server manage independent request ID namespaces.
    - Requests expect a matching response (`result` or `error`); server-to-client push events use JSON-RPC notifications (`method` without `id`).
    - JSON-RPC `error.data` always carries Recon’s structured error envelope (`code`, `retryable`, `details`) from `crates/recon-core/src/error.rs` so callers never parse English strings.
- **Strict schema and version negotiation:**
    - Every connection must complete `initialize` before invoking other methods.
    - `initialize` exchanges `protocolVersion`, client identity, Recon build version/commit, and negotiated `capabilities` (e.g., `modes`, `subscriptions`, `actionBatches`, reserving capability keys for future binary media channels and `AXObserver` streams).
    - Unknown fields in protocol messages are rejected (`additionalProperties: false` in `protocol/host-daemon.v1.json`).
    - When the connecting CLI or client requires a matching build/protocol (including opt-in CLI routing under `decision.0005`’s ad-hoc signing), a mismatch fails explicitly with `DAEMON_VERSION_MISMATCH` rather than degrading silently.

### 4. Multiplexed session ontology

The daemon separates four identities:

| Entity | Identifier | Cardinality & lifecycle |
| --- | --- | --- |
| **Host daemon** | `(pid, pidversion, socket)` | One per socket path (or one `--stdio` process). |
| **Client connection** | Internal connection ID | Many concurrent UDS clients per daemon (1 for `--stdio`). |
| **Host session** | `sessionId` (e.g., `hs_<hex>`) | Many multiplexed per connection. Owns `mode`, monotonic `generation`, optional target binding `(bundlePath, bundleId, pid, pidversion)`, and active event subscriptions. |
| **Native inspection session** | `nativeSessionId` (existing 32-hex ID) | Bound 1:1 to a target process incarnation’s resident Swift helper (`ui session open`). Independent lifecycle; referenced explicitly by host sessions for `ui view` / Catalyst key operations. |

Core host-session RPC methods:

- `session/create`: creates a host session with `mode` (`"observe" | "dry-run" | "background" | "drive"`, default `"background"`), optional `target` binding (resolved via existing exact bundle/instance grammar and locked to `(pid, pidversion)`), and optional initial `subscriptions`. Returns `sessionId`, `mode`, `generation: 1`, resolved target incarnation (if bound), and `driveLease: bool`.
- `session/update`: updates a host session’s `mode` or `subscriptions` (acquiring or releasing the exclusive desktop drive lease when entering/leaving `drive` mode; entering `drive` when another session holds the lease fails with `SESSION_BUSY` without mutating either session).
- `session/cancel`: immediately increments the session’s `generation`, stops any running action batch before its next step, and returns the new `generation`.
- `session/close`: cancels in-flight work, releases subscriptions and any `drive` lease, and removes the host session.
- `session/list`: lists active host sessions visible on the connection (or daemon-wide summary for `daemon status`).

When a client connection closes unexpectedly, the daemon immediately cancels in-flight batches for all host sessions owned by that connection and releases any held `drive` lease so a crashed harness can never strand the desktop or block future `drive` sessions.

### 5. Execution modes, `drive` takeover, and cancellable action batches

#### Mode enforcement

| Mode | Observations | Action execution | Guard / takeover contract |
| --- | --- | --- | --- |
| `observe` | Allowed | Refused (`ACTION_UNAVAILABLE`) | `policy.0005` continuous no-interruption watch |
| `dry-run` | Allowed | Validated & target-resolved; posts **no** OS events; returns planned steps | `policy.0005` continuous no-interruption watch |
| `background` _(default)_ | Allowed | Background-only Recon actions (`click`, `scroll`, `key`, native requests) | `policy.0005` strict no-interruption watch; disturbance fails with `UI_INTERFERENCE` and emits an `interference` event |
| `drive` _(opt-in)_ | Allowed | Foreground-capable actions (`activate`, `click`, `scroll`, `key`); exclusive desktop drive lease | Continuous human-takeover watch; physical pointer move, physical key press, or double-`Esc` increments `generation`, halts execution, and emits a `takeover` event |

#### Synthetic event tagging and takeover detection (`drive` mode)

- Every synthetic `CGEvent` posted by Recon in `drive` mode carries a dedicated Recon tag in `kCGEventSourceUserData` so the daemon’s listen-only event tap distinguishes Recon’s own input from physical user input.
- While a `drive` session is active (and whenever a `drive` action batch is executing), the daemon watches for:
    1. Physical pointer movement exceeding the takeover threshold from the last observed/expected position;
    2. Any untagged physical keyboard key-down or mouse-button-down event;
    3. Global double-`Esc` abort within a short window (e.g., 500 ms).
- Upon detecting takeover, the daemon synchronously increments the `drive` session’s `generation`, sets its cancellation flag so any running action batch stops before its next step (sending only owed key/button release events to avoid stuck modifiers, matching `proposal.0007`), and pushes a `session/event` notification (`type: "takeover"`, naming the trigger reason and the new `generation`).
- Takeover never attempts to restore focus, warp the pointer back, or undo already-delivered input.

#### Capability RPCs and cancellable action batches

- **Observation & management RPCs** wrap Recon’s existing capabilities under the host session’s mode, target binding, and guard without changing evidence semantics:
    - `app/list`, `app/inspect`, `app/launch`
    - `ui/windows`, `ui/ax/tree`, `ui/screenshot`, `ui/correlate`
    - `ui/native/preflight`, `ui/native/open`, `ui/native/close`, `ui/native/view/*`
    - `context/read`
- **Action batches (`session/execute`)**:
    - Accepts `sessionId`, optional `expectedGeneration`, an ordered non-empty `actions` array (capped at a bounded maximum, e.g. 16 steps), and per-step payloads reusing Recon’s validated `click`, `scroll`, `key` grammars plus `activate` (valid only in `drive` mode; refused in `background`/`observe`).
    - Validates the entire batch syntactically before executing step 1.
    - Before each step, checks `session.generation == expectedGeneration` (if supplied) and re-checks target incarnation/window liveness.
    - If `generation` advances mid-batch (via `session/cancel` or human `takeover`), execution stops before the next step and returns partial results with `aborted: true`, `abortReason`, `generation`, per-step outcomes (`outcome: "unverified"` for delivered steps, `skipped` for unexecuted steps), and per-step timing telemetry (lookup, dispatch, settle).
    - If `expectedGeneration` is already behind `session.generation` upon arrival, the request fails immediately with `GENERATION_MISMATCH` without executing any step.
    - All mutating operations on the same target process incarnation are serialized inside the daemon so concurrent sessions cannot interleave conflicting events or helper reads.

### 6. Push event subscriptions

Host sessions subscribe to named topic groups (`control`, `workspace`, `windows`). The daemon emits JSON-RPC notifications:

```json
{
    "jsonrpc": "2.0",
    "method": "session/event",
    "params": {
        "sessionId": "hs_...",
        "generation": 2,
        "seq": 14,
        "tsMs": 1797462400123,
        "event": { "type": "..." }
    }
}
```

- **`control` topic** (enabled by default for every host session):
    - `takeover` — human takeover detected in `drive` mode (`reason`: `pointer_moved` | `key_input` | `button_input` | `double_escape`, new `generation`).
    - `interference` — `policy.0005` disturbance observed during `background`/`observe` work (carrying the existing `InterferenceEvidence` structure).
    - `session_state` — host session `created`, `mode_changed`, `cancelled`, or `closed`.
    - `target_exited` — a bound target incarnation exited or changed `pidversion`.
    - `native_session_state` — state transitions (`opened`, `closed`, `close_unconfirmed`, `reconciled`) for native attachments referenced by the session.
- **`workspace` topic** (opt-in):
    - `frontmost_changed` — frontmost application PID/bundle changed.
    - `space_changed` — active macOS Space changed.
    - `app_launched` / `app_terminated` — workspace application lifecycle changes.
- **`windows` topic** (opt-in; requires either a session target binding or explicit watched targets):
    - `windows_changed` — bounded diff (added, removed, resized/moved window IDs) for watched target incarnations, coalesced on a configurable/bounded cadence so bursty UI animations do not flood slow clients.
- **Backpressure:** Each client connection maintains a bounded outbound notification queue; if a client stops reading and overflows its queue, control events (`takeover`, `session_state`) are never silently dropped behind workspace/window bursts—workspace/window deltas coalesce or report a `droppedEvents` count, and an unresponsive connection is closed cleanly with its sessions cancelled.

### 7. Typed error additions

New `ErrorCode` variants added to `crates/recon-core/src/error.rs` and published in `recon schema`:

- `DAEMON_UNAVAILABLE` — requested daemon socket is not running or cannot be reached (non-retryable unless operator starts the daemon).
- `DAEMON_ALREADY_RUNNING` — `recon daemon start` found an already-live daemon at the target socket.
- `DAEMON_VERSION_MISMATCH` — running daemon’s build revision or protocol version does not match the client’s requirement.
- `SESSION_BUSY` — another session already holds the exclusive desktop `drive` lease (or a conflicting exclusive operation is in flight).
- `GENERATION_MISMATCH` — command’s `expectedGeneration` is stale because the host session was cancelled or taken over by the user.

## Compatibility

- **Standalone CLI:** Fully backward-compatible. All existing `recon` commands run standalone by default with unchanged flags, JSON schemas, exit codes, and `policy.0005` guarantees.
- **Existing native sessions:** On-disk `SessionStore` records and the injected helper wire protocol (`HELPER_PROTOCOL = 2`) remain compatible; no helper binary protocol change is required by this proposal.
- **`policy.0005` revision:** Opt-in only. No existing caller enters `drive` mode without explicitly creating or updating a daemon host session with `mode: "drive"`.

## Implications on adoption

- No new setup steps for users who continue using standalone `recon` CLI commands.
- Users who run `recon daemon start` or `recon daemon serve --stdio` continue granting Accessibility, Screen Recording, and Post Event permissions to the `recon` executable (`me.malstrom.recon`), with grants re-applied after ad-hoc Homebrew upgrades per [decision.0005](../decisions/0005-homebrew-ad-hoc-privacy-identity.md). After upgrading `recon`, an already-running older daemon must be stopped and restarted so the CLI/client build check succeeds.
- Using `drive` mode’s keyboard/double-`Esc` takeover detection may additionally require macOS Input Monitoring (Listen Event) permission on `recon` (see [Open questions](#open-questions)).
- Adoption is completely reversible: stopping the daemon and omitting opt-in daemon routing returns Recon to pure one-shot CLI execution.

## Scope

- Revise [policies/0005-ui-no-interruption.md](../policies/0005-ui-no-interruption.md) (after human approval) to document the opt-in `drive` mode and human-takeover abort contract.
- Add the host daemon runtime, owner-only UDS listener + `--stdio` transport, `LOCAL_PEERTOKEN` verification, and NDJSON JSON-RPC 2.0 server (in a dedicated crate or workspace module structure adhering to `mise run crates`).
- Publish `protocol/host-daemon.v1.json` (JSON Schema 2020-12) and contract tests verifying request/response/notification schemas and `additionalProperties: false`.
- Add `recon daemon start | stop | status | serve` commands, opt-in CLI daemon routing, and the new `ErrorCode` variants in `crates/recon/src/cli/registry.rs` and `crates/recon-core/src/error.rs`.
- Refactor `recon-ui-guard-macos` to support a persistent daemon monitor alongside one-shot guards, adding `drive`-mode synthetic event tagging and physical takeover detection (pointer, keyboard/button, double-`Esc`).
- Implement multiplexed host sessions, exclusive `drive` lease management, generation-checked cancellable action batches (`session/execute`), native-session coordination, and `control` / `workspace` / `windows` push event subscriptions.
- Add unit, integration, protocol-schema, and live macOS fixture tests (against `ReconFixture.app`, including multi-client multiplexing, opt-in CLI routing, `background` interference rejection, and `drive` takeover abort), plus `guides/host-daemon.md` and updates to `guides/cli-contract.md` and `guides/macos-ui-interaction.md`.

### Out of scope

- **Continuous binary visual/video frame streaming (Shape B):** ScreenCaptureKit streaming, change-gated dirty-rect diffing (like Freefall’s `FrameGate`), and out-of-band binary frame transport (`SCM_RIGHTS` / dedicated media socket) are deferred to a follow-on proposal so this slice stays focused on the control plane, multiplexing, and safety invariants.
- **Live `AXObserver` push notifications:** Per-PID accessibility observer run loops and AX notification throttling are deferred to a follow-on proposal.
- **ACP client adapter:** Connecting Recon’s daemon to an external ACP-speaking agent to provide a Skydive-style inversion-of-control harness is a separate follow-on proposal (and cleanly layered on top of this JSON-RPC 2.0 protocol).
- **Audio, STT/TTS, LLM/model loops, and on-screen drawing overlays:** LLM orchestration remains a [VISION.md](../VISION.md) non-goal; visual annotations (`ink.draw`) and audio pipelines are outside this proposal.
- **Remote network / TCP WebSocket exposure:** The daemon listens only on local owner-private Unix domain sockets or `--stdio`. Authenticated remote hosts remain future work per [VISION.md](../VISION.md).
- **New input gesture primitives:** Hover, drag-and-drop, trackpad gestures, and arbitrary text injection remain outside scope.

## Preview

- **Artifact:** Installable `recon` executable (built locally and uploaded via the PR’s `macos-preview` `recon-macos-arm64` archive alongside `ReconFixture.app`).
- **Reason:** Recon is a macOS CLI whose daemon lifecycle, `LOCAL_PEERTOKEN` Unix socket, opt-in CLI routing, persistent guard, and `drive`-mode human takeover must be exercised live against a real running macOS desktop and `ReconFixture.app`.

## Policies and decisions checked

- **[policy.0001](../policies/0001-cli-command-and-error-contract.md)** — Honored. All `recon daemon` commands, opt-in routing options, and new `ErrorCode` variants are defined in `crates/recon/src/cli/registry.rs` and `crates/recon-core/src/error.rs`, and JSON-RPC errors carry the same typed error codes.
- **[policy.0005](../policies/0005-ui-no-interruption.md)** — **Proposed revision (conflict surfaced explicitly).** Today `policy.0005` states that no exception authorizes interrupting the person to make an operation work. This proposal preserves that rule for all standalone CLI commands and for `observe`, `dry-run`, and `background` daemon sessions, while proposing a bounded revision to allow an explicitly requested `drive` session mode governed by an exclusive desktop lease and immediate human-takeover abort.
- **[decision.0004](../decisions/0004-homebrew-bottle-releases.md)** — Honored. The daemon lives inside the existing `recon` executable shipped in the Homebrew formula; no second user-facing binary or cask is introduced.
- **[decision.0005](../decisions/0005-homebrew-ad-hoc-privacy-identity.md)** — Honored. The daemon disclaims privacy responsibility once at startup to keep `me.malstrom.recon` as the responsible identity and fails on build/protocol mismatch after ad-hoc Homebrew upgrades rather than silently running mismatched binaries or falling back to a launcher’s grants.
- **[decision.0006](../decisions/0006-native-helper-may-manipulate-targets.md)** — Honored. No new injected helper operations are added by this proposal; existing helper operations remain bounded and subject to `policy.0001` and `policy.0005`.

## Future directions

- **Live visual frame streaming (Shape B):** Negotiate an out-of-band binary media socket or `SCM_RIGHTS` shared-memory frame ring via `initialize` capabilities, pairing ScreenCaptureKit with change-gated dirty-rect emission (inspired by Freefall’s `FrameGate`) without blocking JSON-RPC control traffic.
- **ACP client adapter:** A thin adapter speaking ACP on one side and Recon’s daemon JSON-RPC protocol on the other, enabling Skydive-style inversion of control where Recon pushes live desktop/session context into any ACP-compatible agent and executes its computer-use tool callbacks natively.
- **Live `AXObserver` subscriptions:** Subscribe to per-PID macOS Accessibility notifications (`AXFocusedUIElementChanged`, `AXValueChanged`, `AXWindowCreated`) as an additional topic family in `session/update`.
- **Authenticated remote host forwarding:** Bridging the local Unix socket protocol over an authenticated remote tunnel (such as SSH or mTLS) once local daemon workflows are proven.
- **Boot-scoped durable session store:** Addressing `recon-h3u` so on-disk native session records also scope cleanly to host boot identity across reboots.

## Alternatives considered

- **Include continuous binary frame streaming in v1 (Shape B):** Rejected for v1 because combining daemon lifecycle, protocol multiplexing, `policy.0005` revision, and ScreenCaptureKit/encoding/backpressure tuning in one proposal violates single-slice sizing and entangles independent design decisions.
- **Embedded `--stdio`-only server without a background daemon (Shape C):** Rejected as the sole transport because it cannot share a single disclaimed privacy identity, persistent guard, or target state across multiple concurrent clients or opt-in CLI invocations.
- **Transparent auto-starting daemon for all existing CLI commands in v1:** Rejected for v1 to avoid surprise background processes, implicit restart complexity after Homebrew upgrades, and broad compatibility risk across existing shell workflows; opt-in CLI routing delivers the speedups cleanly while keeping default CLI semantics unchanged.
- **Loopback WebSocket transport (as in Freefall):** Rejected for local IPC because TCP loopback loses kernel `LOCAL_PEERTOKEN` peer-credential authentication, requires managing ports and bearer secrets, and diverges from Recon’s existing owner-only Unix socket security model.
- **Custom length-prefixed binary-framed envelope protocol instead of NDJSON JSON-RPC 2.0:** Rejected for the v1 control plane because line-delimited JSON-RPC 2.0 matches ACP and `codex app-server` wire-for-wire, is directly inspectable with standard Unix tools, and avoids head-of-line blocking when future binary media streams use an out-of-band channel.
- **Keep `policy.0005` strictly background-only with no `drive` mode:** Rejected because collaborative foreground driving with instant human takeover is a core motivation of the Skydive-inspired daemon model and depends directly on persistent session-level monitoring and generation-checked cancellation.

## Open questions

- [NEEDS CLARIFICATION: Where should the default per-user Unix domain socket live (e.g., an owner-only `0700` directory under `$HOME/Library/Caches/me.malstrom.recon/` or `$TMPDIR` staying well under macOS’s 103-byte `sun_path` limit), and should `recon daemon start` stay running until `recon daemon stop` or support an optional `--idle-timeout`?]
- [NEEDS CLARIFICATION: For `drive` mode’s human-takeover detection, should the pointer-movement threshold be fixed (e.g., 6 logical points) or configurable per session, and should entering `drive` mode require macOS Input Monitoring (`CGPreflightListenEventAccess`) so physical keyboard and double-`Esc` takeover work reliably across all applications?]
- [NEEDS CLARIFICATION: In `drive` mode, should actions post global session-level `CGEvent`s after explicit window activation (matching physical user input and avoiding background Catalyst/non-control limitations) or continue using window-addressed `CGEventPostToPid`?]
- [NEEDS CLARIFICATION: What exact CLI spelling should opt-in daemon routing use (e.g., `--daemon` / `--socket PATH` plus `RECON_DAEMON_SOCKET`), and should opting in when no daemon is running always fail fast with `DAEMON_UNAVAILABLE` rather than falling back to one-shot execution?]
- [NEEDS CLARIFICATION: Should host sessions live strictly for the lifetime of the client connection that created them (guaranteeing automatic cleanup and drive-lease release on disconnect), or should v1 also allow detached, re-attachable host sessions (`session/attach`)?]

## Acknowledgments

This proposal was shaped by OpenAI’s [Skydive](https://openai.com/index/meet-skydive/) and Christian Sparks’s technical reverse-engineering notes on its event architecture, [`walidboulanouar/freefall`](https://github.com/walidboulanouar/freefall)’s schema-first wire contract and `kCGEventSourceUserData` event tagging, [`saadkamal/opensky`](https://github.com/saadkamal/opensky)’s generation-based cancellation and takeover guard, and the [Agent Client Protocol](https://agentclientprotocol.com/) specification.
