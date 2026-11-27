# Quickstart: Validate OBS Control for v1

A guide to validate the feature works end-to-end, mapped directly to the Acceptance Scenarios
in `spec.md`. Contains no implementation code — see `contracts/` for message shapes and
`data-model.md` for entities.

## Preparation

1. Install OBS Studio 28+ (has obs-websocket v5 built in). Settings → WebSocket Server
   Settings → Enable WebSocket server; note the port (default `4455`) and password (if set).
2. In OBS, create 2 scenes ("Scene A", "Scene B"), each with at least 1 source, one of which is
   an audio source (e.g. "Mic"). Enable Replay Buffer under Settings → Output.
3. Run the Host (`host/src-tauri`) with the OBS extension installed, pointed at the OBS
   instance from step 1 (configuring the obs-websocket connection is part of the onboarding
   flow, assumed to already exist — see Assumptions in spec.md).
4. Use a WebSocket test client (e.g. `websocat` or a small script) to connect to
   `ws://<host>:<port>/controller`, acting as a "phone" per
   `contracts/phone-host-ws-contract.md`. Open **two** such clients to test multi-controller
   scenarios.

## Scenario 1 — Switch scenes, always know which one is live (User Story 1 / SC-001, SC-002)

1. Send a `command` `switch_scene` with `target: "Scene B"` from client 1.
2. **Expected**: receive an `ack` with `result: success` within ≤150ms; both client 1 and
   client 2 receive a `state_event` `scene_changed` reporting `Scene B` as `is_active: true`.
3. Switch scenes directly in the OBS UI (not via either client).
4. **Expected**: both clients receive a corresponding `state_event` `scene_changed`, with no
   reconnect needed.
5. Rename "Scene A" to "Scene A2" directly in OBS.
6. **Expected**: clients receive the updated name without restarting the Host or the app.

## Scenario 2 — Mute and volume fader (User Story 2)

1. Send a `command` `set_mute` with `target: "Mic"`, `value: { "muted": true }`.
2. **Expected**: `ack success`; both clients receive a `state_event` `mute_changed` for "Mic".
3. Unmute "Mic" directly in the OBS Audio Mixer.
4. **Expected**: both clients auto-update with the corresponding `mute_changed`.
5. Send a `command` `set_volume` with `value: { "volume_db": -10.0 }`.
6. **Expected**: `ack success`; the volume level in OBS changes to match; both clients receive
   `volume_changed`.

## Scenario 3 — Stream, record, replay buffer (User Story 3)

1. Send a `command` `start_stream`. **Expected**: `ack success`, `state_event`
   `stream_state_changed` with `is_streaming: true`.
2. Send `start_record`, then `stop_record`, independent of stream state. **Expected**:
   `record_state_changed` has no effect on `is_streaming`.
3. Send `save_replay_buffer` (already enabled in the Preparation step). **Expected**: `ack
   success`, `state_event` `replay_buffer_saved` with `last_saved_at`.
4. Disable Replay Buffer in OBS Settings, then retry `save_replay_buffer`. **Expected**: `ack
   failure` with an `error_message` clearly stating "replay buffer is not enabled in OBS"
   (FR-009).

## Scenario 4 — Losing the OBS connection (Edge Case, FR-011)

1. Turn off OBS (or disconnect its websocket) while the Host keeps running.
2. **Expected**: both clients receive an `error` with `code: obs_disconnected`; every
   `command` sent afterward receives a clear `ack failure`, NOT a hang with no response.
3. Reopen OBS.
4. **Expected**: within ≤5s, both clients receive a full `state_snapshot` again, matching
   SC-005.

## Scenario 5 — Deleting a scene currently referenced (Edge Case, FR-013)

1. Delete "Scene B" directly in OBS while still connected.
2. **Expected**: clients receive a `state_event` `scene_removed` naming "Scene B"; the
   corresponding key (at the UI layer consuming this contract) is marked "no longer exists" —
   the Host/extension only needs to emit the correct event; UI layout is a different feature's
   scope.

## Done

All 5 scenarios above passing is equivalent to validating every Acceptance Scenario in
`spec.md` end-to-end.
