# Implementation Plan: OBS Control for v1

**Branch**: `001-obs-control` | **Date**: 2026-11-27 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/001-obs-control/spec.md`

## Summary

Build an OBS control module in the Host: a **built-in extension** (following the public
Extension API exactly, with no internal shortcut — Constitution Principle II) that connects to
OBS over its existing WebSocket/JSON protocol, keeps a state cache (scene/source/audio/stream/
record/replay), and exposes a set of actions + state from the Host to the phone over a
dedicated **WebSocket/JSON** channel (phone ↔ host). Every command from the phone gets a clear
ack; every state change from OBS (whether changed directly in OBS or from another phone) is
broadcast to all connected phones within 150ms (SC-001/SC-002). V1 only supports exactly one
OBS session per host (locked in Clarifications) and has no preview thumbnail (scene name only).

## Technical Context

**Language/Version**: Rust 1.75+ (Host core, extension runtime), TypeScript (Tauri webview —
desktop settings/status screen, not the main control UI — that's the phone app, outside this
plan's code scope)

**Primary Dependencies**: Tauri 2.x (host shell, cross-platform packaging), `tokio` (async
runtime), `tokio-tungstenite` (WebSocket client to talk to OBS, and WebSocket server to talk to
the phone), `serde`/`serde_json` (JSON encoding), the `obs-websocket` v5 protocol (built into
OBS Studio 28+, not a Fridy library choice — a constraint from OBS itself)

**Storage**: Local JSON files (extension manifest, install state, config cache) per
Constitution Principle V — no database

**Testing**: `cargo test` for unit tests of action↔obs-websocket request mapping; integration
tests running the Host plus a simulated OBS (a mock WebSocket server that speaks the
obs-websocket protocol correctly) to verify the spec's acceptance scenarios; contract tests for
the JSON schema of the two contracts below

**Target Platform**: Windows, macOS, Linux (Host); the phone is a client consuming the
contract — building the phone UI is a separate feature/plan

**Project Type**: Desktop control-plane application + two communication contracts (internal
extension↔host, and public phone↔host) — see Project Structure

**Performance Goals**: command ack and state-change broadcast within ≤150ms on LAN/USB
(SC-001, SC-002); full state resync within ≤5s after OBS reconnects (SC-005)

**Constraints**: the OBS extension MUST run isolated from the host core (Principle II: a
crashing/hanging extension must not crash the host); every OBS action MUST go through the
public Extension API, with no dedicated code path for OBS; no account required for these
actions (Principle V)

**Scale/Scope**: one OBS session per host (locked in); up to roughly 8 concurrently connected
phones/controllers to the same host (a reasonable estimate for one streamer plus a few
co-hosts/mods, see research.md)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Assessment | Notes |
|---|---|---|
| I. Reliability First (NON-NEGOTIABLE) | PASS (narrower scope than the full principle) | This plan implements per-command ack (FR-010), separates OBS↔host state from phone↔host state (FR-011), and auto-resyncs after reconnect (SC-005). Wi-Fi/USB failover and command queueing for a **lost phone↔host connection** belong to a separate "Connectivity & Reliability" feature (noted in spec Assumptions) — this plan assumes the phone↔host channel already exists and is responsible only for the OBS side. |
| II. Extension-First Architecture | PASS (with a tradeoff, see Complexity Tracking) | OBS is installed as an extension running in its own process, using the exact same Extension API (manifest, permissions, IPC) that third-party extensions will use later. |
| III. State Fidelity | PASS | Every scene/source/mute/volume/stream/record change from OBS is pushed in real time to all connected controllers (FR-002, FR-005, FR-006, FR-012). |
| IV. Freemium Fairness | N/A | This feature runs entirely locally; there is no server-dependent component to charge for. |
| V. Local-First Data Ownership | PASS | Extension manifest/permissions/config are stored in local JSON files; no account required. |
| VI. Cross-Platform Parity | PASS | Tauri + Rust builds for Windows/macOS/Linux; obs-websocket is also cross-platform. |

**Conclusion**: No violation needing justification beyond the Complexity Tracking entry below
(applying Principle II to a single "built-in" extension from day one instead of deferring it
until a third-party extension exists).

**Post-Phase-1 re-check**: `data-model.md` confirms `ExtensionManifest`/`permissions` is an
explicit entity (no shortcut bypassing permissions for a built-in extension) → Principle II
stays PASS. `contracts/extension-host-ipc.md` clearly defines `register_ack` granting
`granted_permissions` and a crash/hang detection mechanism (process exit, heartbeat timeout) →
Principle I/II stay PASS. `contracts/phone-host-ws-contract.md` defines a mandatory `ack` for
every `command` and a dedicated `error` for `obs_disconnected` → Principle I/III stay PASS. No
new violations introduced after design.

## Project Structure

### Documentation (this feature)

```text
specs/001-obs-control/
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md         # Phase 1
├── quickstart.md         # Phase 1
├── contracts/            # Phase 1
│   ├── extension-host-ipc.md
│   └── phone-host-ws-contract.md
└── tasks.md              # Phase 2 (/speckit-tasks)
```

### Source Code (repository root)

This is the project's first feature, so this plan also lays the groundwork for the shared Rust
workspace structure going forward (the extension runtime will be reused by every other
extension, not just OBS).

```text
host/                              # Tauri desktop app (control-plane)
├── src-tauri/
│   ├── src/
│   │   ├── main.rs                 # Starts the host, loads installed extensions
│   │   ├── extension_host/         # Extension lifecycle runtime (shared, reusable)
│   │   │   ├── manifest.rs         # Parse/validate Extension Manifest + permissions
│   │   │   ├── process.rs          # Spawn/supervise extension process, restart on crash/hang
│   │   │   └── ipc.rs              # JSON-RPC over local IPC (see contracts/extension-host-ipc.md)
│   │   ├── controller_server/      # WebSocket server for phones
│   │   │   ├── ws.rs               # Receives commands, sends ack + state broadcast
│   │   │   └── command_registry.rs # Maps action → the extension that handles it
│   │   └── config/                 # Reads/writes local JSON files (Principle V)
│   └── Cargo.toml
├── extensions/
│   └── obs/                        # Built-in OBS control extension (runs in its own process)
│       ├── src/
│       │   ├── main.rs             # Extension process entry point
│       │   ├── obs_client.rs       # Client speaking the obs-websocket v5 protocol
│       │   ├── state_cache.rs      # Caches Scene/Source/AudioSource/StreamSession/ReplayBuffer
│       │   └── actions.rs          # Executes actions (switch scene, mute, fader, stream, record, replay)
│       └── manifest.json           # Declares this extension's permissions + actions + exposed state
└── tests/
    ├── contract/                   # Tests the JSON schema of the two contracts
    ├── integration/                # Host + simulated OBS, running the spec's acceptance scenarios
    └── unit/
```

**Structure Decision**: A single Rust workspace (`host/`) containing the Tauri shell plus a
shared extension runtime, with the built-in OBS extension running as a child process. No phone
app code is created in this plan — the phone is a client consuming
`contracts/phone-host-ws-contract.md`; building the phone UI is the scope of a different
feature/plan.

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| Running the OBS extension in its own process (instead of calling functions directly in the host) from the very first feature | Constitution Principle II requires *every* feature, including OBS, to use the real Extension API and process isolation — no "internal shortcut." Getting this right from the start means the API is proven by real usage, not an assumed API nobody has used yet. | Writing OBS logic directly into the host core would be faster for v1, but directly violates Principle II and creates technical debt requiring a full rewrite once the extension system opens to third parties — exactly what the Product Spec warns against. |
