---

description: "Task list template for feature implementation"
---

# Tasks: OBS Control for v1

**Input**: Design documents from `specs/001-obs-control/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: No automated TDD/tests required by the spec or plan; the last task in each user story is manually running the corresponding `quickstart.md` scenarios to validate.

**Organization**: Tasks are grouped by user story (P1/P2/P3) so each story can be implemented and tested independently.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an unfinished task)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)

## Path Conventions

Structure per `plan.md` Project Structure: a Rust workspace at `host/`, with `host/src-tauri/src/` (core + shared extension runtime) and `host/extensions/obs/src/` (the built-in OBS extension, running in its own process).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Initialize the Rust workspace structure per plan.md

- [ ] T001 Create Rust workspace structure (`host/src-tauri/src/`, `host/extensions/obs/src/`, `tests/{contract,integration,unit}/`) per plan.md Project Structure
- [ ] T002 Initialize Cargo workspace members with Tauri 2.x, `tokio`, `tokio-tungstenite`, `serde`/`serde_json` in `host/Cargo.toml`, `host/src-tauri/Cargo.toml`, `host/extensions/obs/Cargo.toml`
- [ ] T003 [P] Configure `rustfmt.toml`/`clippy` lint config at repo root

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Extension API + IPC + controller WebSocket infrastructure that every user story needs

**⚠️ CRITICAL**: No user story may begin until this phase is complete

- [ ] T004 [P] Implement `ExtensionManifest` parsing/validation (permission whitelist check) in `host/src-tauri/src/extension_host/manifest.rs`, per `data-model.md` `ExtensionManifest.permissions`
- [ ] T005 Write `host/extensions/obs/manifest.json` declaring `id: "fridy.obs"`, `permissions: ["obs.control", "network.outbound.local"]`, `actions`, `events` per `data-model.md` `ExtensionManifest` (depends on T004)
- [ ] T006 [P] Implement extension process spawn/supervise in `host/src-tauri/src/extension_host/process.rs`, tracking `ExtensionInstance.process_status` per `data-model.md` (depends on T004)
- [ ] T007 Implement crash/hang detection + rate-limited restart in `host/src-tauri/src/extension_host/process.rs`, using `ExtensionInstance.last_heartbeat_at` and `.restart_count_window` per `data-model.md`, emitting `error.code = extension_crashed` per `contracts/extension-host-ipc.md` (depends on T006)
- [ ] T008 [P] Implement the extension↔host IPC channel (messages `register`/`register_ack`/`heartbeat`/`invoke_action`/`action_result`/`state_changed`/`obs_connection_status`) in `host/src-tauri/src/extension_host/ipc.rs` per `contracts/extension-host-ipc.md`
- [ ] T009 [P] Implement the controller WebSocket server accepting phone connections, tracking `ControllerConnection.connection_id`/`.connected_at`/`.last_seen_at` in `host/src-tauri/src/controller_server/ws.rs` per `data-model.md`
- [ ] T010 Implement `command` envelope parsing and `ack` generation (`success`/`failure`/`expired`) in `host/src-tauri/src/controller_server/ws.rs` per `contracts/phone-host-ws-contract.md`; return `ack.result = failure` with `error_message` when `ExtensionInstance.obs_connection_status != connected` (FR-011) (depends on T008, T009)
- [ ] T011 [P] Implement `command_registry` mapping `ControlCommand.action` → the handling extension's `manifest_id` in `host/src-tauri/src/controller_server/command_registry.rs` per `data-model.md` `ControlCommand.action`
- [ ] T012 [P] Implement local JSON config read/write (`schema_version`, installed manifests, settings) in `host/src-tauri/src/config/` per Constitution Principle V
- [ ] T013 Wire up `extension_host`, `controller_server`, `config` at startup in `host/src-tauri/src/main.rs` (depends on T004-T012)

**Checkpoint**: Extension API + IPC + controller server infrastructure ready — begin user story implementation

---

## Phase 3: User Story 1 - Switch scenes and always know which one is live (Priority: P1) 🎯 MVP

**Goal**: The user switches scenes with a single tap and always sees the correct live scene, even when the scene changes directly in OBS or from another phone.

**Independent Test**: Connect Fridy to an OBS session with ≥2 scenes, tap the scene-switch button on the phone and confirm OBS switches to the correct scene + the button updates to "live"; switch scenes directly in OBS and confirm the phone auto-updates.

### Implementation for User Story 1

- [ ] T014 [P] [US1] Implement the OBS WebSocket client connection + Hello/Identify handshake (SHA-256 challenge auth) in `host/extensions/obs/src/obs_client.rs` per `research.md` §1
- [ ] T015 [P] [US1] Implement the Scene state cache (`name`, `source_names`, `is_active`) in `host/extensions/obs/src/state_cache.rs` per `data-model.md` entity Scene (depends on T014)
- [ ] T016 [US1] Implement the `switch_scene` action in `host/extensions/obs/src/actions.rs` calling obs-websocket `SetCurrentProgramScene` (FR-001) (depends on T015)
- [ ] T017 [US1] Subscribe to OBS events `CurrentProgramSceneChanged` and `SceneListChanged`/`SceneNameChanged`/`SceneCreated`/`SceneRemoved`, emitting `state_changed` `scene_changed`/`scene_removed` per `contracts/extension-host-ipc.md` (FR-002, FR-012, FR-013) (depends on T015)
- [ ] T018 [US1] Register `switch_scene` in `command_registry` and route `invoke_action`/`action_result` into an `ack` per `contracts/phone-host-ws-contract.md` (depends on T011, T016)
- [ ] T019 [US1] Assemble and send `state_snapshot.scenes` when a phone first connects, in `host/src-tauri/src/controller_server/ws.rs` (depends on T015, T009)
- [ ] T020 [US1] Broadcast `state_event` `scene_changed`/`scene_removed` to every connected phone (FR-002, FR-013) (depends on T017, T009)
- [ ] T021 [US1] Manually run Scenario 1 from `quickstart.md` against the Host + a real OBS instance, confirming the SC-001/SC-002 (≤150ms) budget

**Checkpoint**: User Story 1 is functional and independently testable — MVP demo ready

---

## Phase 4: User Story 2 - Manage audio while live (Priority: P2)

**Goal**: Mute/unmute and adjust the volume fader of individual audio sources in real time, reflecting the correct state regardless of where the change originated.

**Independent Test**: On an OBS session with a "Mic" source, tap mute on the phone and confirm OBS mutes it + the button changes color; drag the fader and confirm the OBS volume changes accordingly in real time.

### Implementation for User Story 2

- [ ] T022 [P] [US2] Extend `state_cache` with AudioSource (`volume_db`, `is_muted`) in `host/extensions/obs/src/state_cache.rs` per `data-model.md` entity AudioSource
- [ ] T023 [US2] Implement the `set_mute` and `set_volume` actions in `actions.rs` calling obs-websocket `SetInputMute`/`SetInputVolume` (FR-005, FR-006) (depends on T022)
- [ ] T024 [US2] Subscribe to OBS events `InputMuteStateChanged`/`InputVolumeChanged`, emitting `state_changed` `mute_changed`/`volume_changed` (depends on T022)
- [ ] T025 [US2] Register `set_mute`/`set_volume` in `command_registry` (depends on T011, T023)
- [ ] T026 [US2] Extend `state_snapshot.audio_sources` (`volume_db`, `is_muted`) (depends on T022, T019)
- [ ] T027 [US2] Broadcast `state_event` `mute_changed`/`volume_changed` to every phone (FR-005, FR-006) (depends on T024, T009)
- [ ] T028 [US2] Manually run Scenario 2 from `quickstart.md` against the Host + a real OBS instance

**Checkpoint**: User Story 1 and 2 both work independently

---

## Phase 5: User Story 3 - Start/stop streaming, recording, and save replay buffer (Priority: P3)

**Goal**: Control start/stop stream, start/stop record, save replay buffer, always showing the correct state.

**Independent Test**: Tap "Start Streaming" while not streaming, confirm OBS starts streaming and the button changes state; same for recording; "Save Replay" with replay buffer enabled creates a new replay file, and returns a clear error when it's not enabled.

### Implementation for User Story 3

- [ ] T029 [P] [US3] Implement the StreamSession state cache (`is_streaming`, `is_recording`, `stream_started_at`, `record_started_at`) per `data-model.md` entity StreamSession
- [ ] T030 [P] [US3] Implement the ReplayBufferState state cache (`is_enabled`, `last_saved_at`) per `data-model.md` entity ReplayBufferState
- [ ] T031 [US3] Implement the `start_stream`/`stop_stream`/`start_record`/`stop_record` actions in `actions.rs` (FR-007, FR-008) (depends on T029)
- [ ] T032 [US3] Implement the `save_replay_buffer` action with a clear error when `ReplayBufferState.is_enabled = false` (FR-009) (depends on T030)
- [ ] T033 [US3] Subscribe to OBS events `StreamStateChanged`/`RecordStateChanged`/`ReplayBufferSaved`, emitting the corresponding `state_changed` (depends on T029, T030)
- [ ] T034 [US3] Register the stream/record/replay actions in `command_registry` (depends on T011, T031, T032)
- [ ] T035 [US3] Extend `state_snapshot.stream_session` and `.replay_buffer` (depends on T029, T030, T019)
- [ ] T036 [US3] Broadcast `state_event` `stream_state_changed`/`record_state_changed`/`replay_buffer_saved` (depends on T033, T009)
- [ ] T037 [US3] Manually run Scenario 3 from `quickstart.md` against the Host + a real OBS instance

**Checkpoint**: All 3 user stories work independently — the full v1 scope is implemented

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Round out reliability across every user story (Edge Cases in spec.md, Constitution Principle I)

- [ ] T038 [P] Implement a full `state_snapshot` resync within ≤5s when `obs_connection_status` transitions back to `connected` (SC-005) in `controller_server/ws.rs`
- [ ] T039 [P] Enforce a soft limit of ~8 concurrent `ControllerConnection`s per `research.md` §5 in `controller_server/ws.rs`
- [ ] T040 Manually run Scenario 4 (OBS disconnect) and Scenario 5 (deleting a referenced scene) from `quickstart.md` end-to-end
- [ ] T041 [P] Get a clean `cargo clippy --all-targets -- -D warnings` pass across the whole workspace
- [ ] T042 Document the permission-approval flow for the built-in OBS extension (manifest shown to the user at install time) in `host/extensions/obs/README.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS every user story
- **User Stories (Phase 3-5)**: All depend on Foundational; can be done in parallel or in P1→P2→P3 order
- **Polish (Phase 6)**: Depends on whichever user stories you want polished

### User Story Dependencies

- **US1 (P1)**: After Foundational — no dependency on US2/US3
- **US2 (P2)**: After Foundational — independent of US1 (shares the `state_cache`/`command_registry` skeleton already laid down in Foundational, without blocking US1)
- **US3 (P3)**: After Foundational — independent of US1/US2

### Parallel Opportunities

- T003 (Setup) runs in parallel with T001-T002 once the workspace exists
- T004, T006, T008, T009, T011, T012 (Foundational) can run in parallel (different files)
- T014, T015 (US1), T022 (US2), T029, T030 (US3) can run in parallel across stories once Foundational is done
- T038, T039, T041, T042 (Polish) run in parallel

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (BLOCKS every story)
3. Complete Phase 3: User Story 1
4. **STOP and validate**: run Scenario 1 from `quickstart.md`
5. Demo the scene-switching MVP

### Incremental Delivery

1. Setup + Foundational → Extension API/IPC/controller server foundation
2. US1 → validate independently → demo (scene-switching MVP)
3. US2 → validate independently → demo (mute + fader)
4. US3 → validate independently → demo (stream/record/replay)
5. Polish → 5s resync, controller limit, OBS-disconnect/scene-deletion edge cases

## Notes

- No automated test tasks since the spec/plan does not require TDD; instead, each story ends with a manual scenario from `quickstart.md`
- Every constrained field (e.g., only one `Scene.is_active = true` at a time, `ReplayBufferState.is_enabled`) is cited directly to `data-model.md` rather than restating the validation rule
- Stop at any checkpoint to validate a story independently before moving to the next one
