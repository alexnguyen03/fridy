# Phase 0 Research: OBS Control for v1

No `NEEDS CLARIFICATION` remains in the Technical Context after locking in the stack
(Tauri+Rust, WebSocket/JSON) with the user. The items below are best-practice research for
each identified dependency and integration point.

## 1. The obs-websocket v5 protocol

- **Decision**: Use the `obs-websocket` v5 protocol directly (built into OBS Studio 28+, no
  external plugin needed). Communication is JSON over WebSocket, default port `4455`, with a
  `Hello` → `Identify` handshake (including SHA-256 challenge/salt authentication if OBS has a
  password set), followed by sending `Request` messages (with a `requestId`) that receive
  `RequestResponse`, and receiving pushed `Event` messages when OBS state changes (e.g.,
  `CurrentProgramSceneChanged`, `InputMuteStateChanged`, `InputVolumeChanged`,
  `StreamStateChanged`, `RecordStateChanged`).
- **Rationale**: This is the official, built-in protocol, requiring the user to install nothing
  beyond enabling "WebSocket Server" in OBS Settings — aligning with the "auto-detect OBS" goal
  (P1, Onboarding) and avoiding the need to maintain an external plugin.
- **Alternatives considered**: The `obs-websocket` v4 plugin (old, deprecated, missing many
  events needed for State Fidelity) — rejected because OBS 28+ has replaced it with the
  built-in v5. Legacy `Scripting` via Lua/Python — rejected because it lacks a real-time,
  bidirectional channel suited to a control surface.

## 2. Reconnect & backoff pattern for the WebSocket (host↔OBS)

- **Decision**: Auto-reconnect with exponential backoff plus jitter (starting ~0.5s, capping at
  ~10s), with ping/pong keepalive on the obs-websocket protocol's own cycle; on successful
  reconnect, proactively re-fetch full state (scene list, input list, stream/record status) to
  resync, rather than waiting on events alone.
- **Rationale**: Event-only resync risks missing events that fired exactly during the outage;
  pulling full state after reconnect guarantees SC-005 (resync within ≤5s) without depending on
  OBS re-sending lost events.
- **Alternatives considered**: Relying on events alone after reconnect (risks state drift);
  continuous polling instead of event-driven updates (more resource-intensive, against the
  host's "lightweight" design intent).

## 3. Extension process isolation (Constitution Principle II)

- **Decision**: Every extension — including the built-in OBS extension — runs as a separate
  **child process**, communicating with the host via JSON-RPC over local IPC (v1 uses an
  internal WebSocket on `localhost`, the same technology as the phone↔host channel, to reduce
  the number of protocols to maintain). The host supervises child processes: on crash → log +
  restart with a rate/time-window limit; if no heartbeat response within N seconds → treat as
  "hung," kill and restart.
- **Rationale**: Rust doesn't guarantee safe in-process panic/hang isolation (an improperly
  caught panic can still affect the shared runtime); an OS-level process is the most reliable
  isolation boundary, matching the requirement that "a failing extension must not crash the
  host" (Principle II).
- **Alternatives considered**: Thread-based isolation with `catch_unwind` in the same process —
  rejected because it can't contain a "hang" (infinite loop) and a panicking thread can still
  leave shared state corrupted; a WASM sandbox — good for the future (fully untrusted
  third-party extensions) but more complexity than needed for a built-in v1 extension, left as
  future research for the "public extension marketplace" feature.

## 4. TTL-bounded command queue (applies at the OBS boundary, not the phone↔host boundary)

- **Decision**: When the host↔OBS connection briefly drops, OBS control commands arriving from
  the phone are held in a size-bounded queue (e.g., 20 commands), each with an `expires_at`
  (e.g., +3s from receipt); expired commands are discarded when the queue is flushed on OBS
  reconnect, and the phone receives an "expired" ack instead of a late success.
- **Rationale**: Avoids a situation where a user taps mute 5 times during an OBS outage and all
  5 fire at once on reconnect, causing unexpected behavior; matches the "don't run stale
  commands" principle already applied to the phone↔host queue in the Connectivity feature,
  reapplied here at the host↔OBS boundary.
- **Alternatives considered**: No queue, commands fail immediately when OBS disconnects —
  simpler, but a poor experience for very short outages (<1s, e.g., OBS briefly hangs); an
  unbounded queue with no TTL — risks executing commands that are long stale after a prolonged
  OBS outage.

## 5. Concurrent controller limit

- **Decision**: Design for up to ~8 concurrently connected controllers (phones/tablets) per
  host, broadcasting state via a `tokio::sync::broadcast` channel.
- **Rationale**: The real-world use case is 1 streamer plus a handful of co-hosts/mods; this
  scale doesn't need special optimization for hundreds of connections. The limit can be raised
  later if the Team feature (roadmap) needs it.
- **Alternatives considered**: No hard limit — acceptable at this scale, but having a reference
  number gives load testing a clear target.

## 6. Local config storage

- **Decision**: Store the granted manifest/permissions and extension install state in a JSON
  file in the OS's standard app-data directory (e.g., via Tauri's `app_data_dir` API), with a
  `schema_version` field to support future migrations.
- **Rationale**: Matches Constitution Principle V (JSON file, exportable, no account required);
  `schema_version` avoids having to guess the format when fields change in a later version.
- **Alternatives considered**: Embedded SQLite — too heavyweight for a small config object with
  no complex queries at this scale.
