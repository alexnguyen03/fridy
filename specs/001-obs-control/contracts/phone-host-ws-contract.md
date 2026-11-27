# Contract: Phone ↔ Host WebSocket (OBS control surface)

The WebSocket/JSON channel the phone uses to control OBS through the Host. This is the
OBS-related slice of the overall phone↔host contract; the pairing/connection/
queue-while-disconnected parts belong to the "Connectivity & Reliability" feature and are not
redefined here.

Common envelope for every message (both directions):

```json
{
  "type": "command | ack | state_snapshot | state_event | error",
  "id": "uuid, used to match command ↔ ack (required for command/ack)",
  "ts": "ISO-8601 timestamp"
}
```

## 1. `command` (phone → host)

```json
{
  "type": "command",
  "id": "a5e1...",
  "ts": "2026-11-27T10:00:00Z",
  "action": "switch_scene | set_source_visibility | set_mute | set_volume | start_stream | stop_stream | start_record | stop_record | save_replay_buffer",
  "target": "scene or source name, null if the action needs none (e.g. start_stream)",
  "value": "action parameters if any, e.g. { \"visible\": true } or { \"volume_db\": -12.0 } or { \"muted\": true }"
}
```

Maps directly to FR-001, FR-004, FR-005, FR-006, FR-007, FR-008, FR-009.

## 2. `ack` (host → phone, sent only to the connection that issued the command)

```json
{
  "type": "ack",
  "id": "a5e1...",
  "ts": "2026-11-27T10:00:00.090Z",
  "result": "success | failure | expired",
  "error_message": "null on success; e.g. \"OBS disconnected\" or \"replay buffer is not enabled in OBS\""
}
```

Maps to FR-010. `id` matches the corresponding `command.id`. The time from `command.ts` to
`ack.ts` MUST stay within the SC-001 budget (≤150ms under normal LAN/USB conditions).

## 3. `state_snapshot` (host → phone, sent right when a phone connects or when OBS just reconnected)

```json
{
  "type": "state_snapshot",
  "ts": "...",
  "obs_connection_status": "connected | disconnected | connecting",
  "scenes": [ { "name": "Scene A", "is_active": true } ],
  "sources": [ { "name": "Mic", "scene_name": "Scene A", "is_visible": true, "has_audio": true } ],
  "audio_sources": [ { "source_name": "Mic", "volume_db": -6.0, "is_muted": false } ],
  "stream_session": { "is_streaming": false, "is_recording": false },
  "replay_buffer": { "is_enabled": true, "last_saved_at": null }
}
```

Used to resync the entire state (SC-005) without waiting for individual events.

## 4. `state_event` (host → phone, broadcast to EVERY connected phone)

```json
{
  "type": "state_event",
  "ts": "...",
  "event": "scene_changed | source_visibility_changed | mute_changed | volume_changed | stream_state_changed | record_state_changed | replay_buffer_saved | scene_removed | source_removed",
  "data": "payload matching the field shape of that entity in state_snapshot"
}
```

Maps to FR-002, FR-005, FR-006, FR-012, FR-013 (on `scene_removed`/`source_removed`, the phone
MUST mark the corresponding key as "no longer exists" — see FR-013).

## 5. `error` (host → phone, an error not tied to a specific command)

```json
{
  "type": "error",
  "ts": "...",
  "code": "obs_disconnected | extension_crashed",
  "message": "short, user-displayable description"
}
```

Used when `obs_connection_status` switches to `disconnected` outside the flow of acking a
specific command (FR-011) — e.g., OBS itself crashes mid-live with no pending command.

## General Rules

- Every `command` MUST receive exactly one matching `ack` by `id` (success, failure, or
  expired) — there is no case of silent non-response (FR-010, SC-003).
- When `obs_connection_status != connected`, any OBS-related action MUST return
  `ack.result = failure` with a clear `error_message`, and MUST NOT execute silently then
  falsely report success (FR-011).
- Scene/source names use whatever name OBS assigns (no separate Fridy-specific ID in v1, per
  the assumption in spec.md).
