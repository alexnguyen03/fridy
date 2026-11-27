# Contract: Extension ↔ Host IPC (applies to the built-in OBS extension)

The internal channel between the Host core and an extension process (Constitution Principle
II: the built-in OBS extension uses this exact contract, with no API given priority for being
"built-in"). Uses the same JSON/WebSocket technology as the phone↔host contract to reduce the
number of protocols to maintain (see research.md §3).

## Startup

1. The Host spawns the extension process per the installed `ExtensionManifest`, passing the IPC
   address via an environment variable or argv.
2. The extension connects back to the Host over a local WebSocket
   (`ws://127.0.0.1:<port>/extension-ipc`), sending a `register` message with `manifest_id`.
3. The Host responds with `register_ack`; from this point `ExtensionInstance.process_status =
   running`.

## Message: `register` (extension → host)

```json
{ "type": "register", "manifest_id": "fridy.obs" }
```

## Message: `register_ack` (host → extension)

```json
{ "type": "register_ack", "granted_permissions": ["obs.control", "network.outbound.local"] }
```

The Host only grants the permissions the user approved at install time (see
`ExtensionManifest.permissions` in data-model.md); the extension MUST self-restrict any
behavior outside `granted_permissions`.

## Message: `heartbeat` (extension → host, periodic)

```json
{ "type": "heartbeat", "ts": "..." }
```

Used by the Host to update `ExtensionInstance.last_heartbeat_at`; if none is received within
the configured window (see research.md §3), the Host treats the extension as "hung" and
restarts it.

## Message: `invoke_action` (host → extension)

```json
{
  "type": "invoke_action",
  "request_id": "matches ControlCommand.command_id on the phone↔host side",
  "action": "switch_scene | set_source_visibility | set_mute | set_volume | start_stream | stop_stream | start_record | stop_record | save_replay_buffer",
  "target": "...",
  "value": "..."
}
```

The Host receives a `command` from the phone (see the phone-host-ws contract), looks it up in
`command_registry` to find which extension handles it, then forwards it as `invoke_action` —
in v1, always the OBS extension.

## Message: `action_result` (extension → host)

```json
{
  "type": "action_result",
  "request_id": "...",
  "result": "success | failure",
  "error_message": "null on success"
}
```

Used by the Host to generate the `ack` sent back to the phone that originated the command
(phone-host-ws contract, section 2).

## Message: `state_changed` (extension → host, on receiving an event from obs-websocket)

```json
{
  "type": "state_changed",
  "event": "scene_changed | mute_changed | volume_changed | stream_state_changed | record_state_changed | replay_buffer_saved | scene_removed | source_removed",
  "data": "payload matching the shape of the corresponding phone↔host state_event"
}
```

The Host forwards this directly as a `state_event` broadcast to all connected phones
(phone-host-ws contract, section 4) — the Host doesn't need to understand the business meaning
of the payload, only relay it.

## Message: `obs_connection_status` (extension → host)

```json
{ "type": "obs_connection_status", "status": "connected | connecting | disconnected" }
```

The Host updates `ExtensionInstance.obs_connection_status` and forwards it to every phone
(either as `state_snapshot.obs_connection_status`, or as an `error` if it transitions to
`disconnected` — see phone-host-ws contract, sections 3 and 5). This is where FR-011
(separating OBS state from phone↔host state) is enforced.

## Process-level errors (not via JSON message)

- Extension process crash (non-zero exit code or panic): the Host detects this via process
  exit, sets `process_status = crashed`, logs it, then enters `restarting` subject to
  `restart_count_window`.
- Extension doesn't send a `heartbeat` within its window: the Host treats it as "hung," kills
  the process, sets `process_status = restarting`.
- In both cases above, the Host MUST send an `error` (code `extension_crashed`) to every
  connected phone before the restart completes, so the UI doesn't silently "hang."
