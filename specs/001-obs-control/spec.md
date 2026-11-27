# Feature Specification: OBS Control for v1

**Feature Branch**: `001-obs-control`

**Created**: 2026-11-27

**Status**: Draft

**Input**: User description: "OBS control for v1"

## Clarifications

### Session 2026-11-27

- Q: Does Fridy v1 need to control multiple OBS sessions at once from one host, or only support exactly one OBS session at a time? → A: Only one OBS session at a time (one host ↔ one OBS); switching to a different OBS requires disconnecting/reconnecting.
- Q: Should each scene's preview thumbnail update continuously, periodically, or just be captured once? → A: No preview thumbnail in the MVP; each scene shows only its name to keep things simple.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Switch scenes and always know which one is live (Priority: P1)

A streamer who is live opens the deck on their phone, clearly sees which scene is currently
on air (that scene's button is lit/colored differently, its name is clearly shown), and taps
once to switch to another scene — the new scene's button immediately flips to "live" with no
wait or extra action needed.

**Why this priority**: Switching scenes is the most frequent action during a live session and
the main reason someone picks up their phone; if the button doesn't accurately reflect the
live scene (the Touch Portal failure mode called out in the Product Spec), users lose trust in
the entire app.

**Independent Test**: Connect Fridy to an OBS session with at least 2 scenes, tap a scene
button (shown by name) on the phone, confirm OBS switches to the correct scene and the
corresponding phone button flips to "live"; switch scenes directly in OBS (not via the phone)
and confirm the phone auto-updates accordingly.

**Acceptance Scenarios**:

1. **Given** OBS is on Scene A and the phone is connected, **When** the user taps the Scene B
   button on the phone, **Then** OBS switches to Scene B and the Scene B button on the phone
   shows "live" state, while the Scene A button returns to its normal state.
2. **Given** the phone is connected, **When** the user switches scenes directly in the OBS
   desktop UI, **Then** the phone automatically updates the live-scene button to match OBS,
   with no user action or app reload required.
3. **Given** the user just renamed, added, or removed a scene in OBS, **When** the phone is
   still connected, **Then** the scene list and displayed names on the phone update
   accordingly, with no app restart required.

---

### User Story 2 - Manage audio while live (Priority: P2)

A streamer needs to quickly mute/unmute the mic (e.g., coughing, someone at the door) and
adjust the volume of individual audio sources (mic, music, game audio) via a slider while
live, without leaving the control deck.

**Why this priority**: Muting is an urgent action requiring instant feedback; the lack of a
volume fader is a competitor weakness explicitly called out in the Product Spec (Touch Portal
only has buttons, no fader).

**Independent Test**: On an OBS session with a configured mic source, tap the mute button on
the phone and confirm the mic is instantly muted in OBS, with the button changing color (e.g.,
red) to show the mute state; drag a source's volume fader and confirm the volume level in OBS
changes accordingly in real time.

**Acceptance Scenarios**:

1. **Given** the "Mic" audio source is unmuted, **When** the user taps the "Mic" mute button
   on the phone, **Then** OBS mutes "Mic" immediately and the button switches to "muted" state
   (e.g., red).
2. **Given** "Mic" was muted directly in OBS (not via the phone), **When** the phone is still
   connected, **Then** the "Mic" mute button on the phone automatically shows the correct
   "muted" state.
3. **Given** an audio source has a fader on the phone, **When** the user drags the fader,
   **Then** that source's volume level in OBS changes in real time to match the fader
   position.

---

### User Story 3 - Start/stop streaming, recording, and save replay buffer (Priority: P3)

A streamer uses the deck to start/stop a live stream, start/stop local recording, and save a
replay buffer clip (e.g., a highlight just happened) right from their phone, always knowing
the current state (live or not, recording or not) just by looking at the button.

**Why this priority**: These are important actions but occur less frequently during a live
session than scene switching or audio adjustments (P1, P2); still P0 in the Product Spec, but
less urgent in terms of tap frequency.

**Independent Test**: Tap "Start Streaming" on the phone while OBS is not streaming, confirm
OBS starts streaming and the button flips to "live" state; same for recording; tap "Save
Replay" when the replay buffer is enabled in OBS and confirm a new replay file is created.

**Acceptance Scenarios**:

1. **Given** OBS is not streaming, **When** the user taps "Start Streaming", **Then** OBS
   starts streaming and the button switches to "live" state; tapping again to stop returns
   the button to its normal state.
2. **Given** OBS is not recording, **When** the user taps "Start Recording", **Then** OBS
   starts recording and the button switches to "recording" state; tapping again to stop
   returns the button to its normal state.
3. **Given** the replay buffer is already enabled in OBS configuration, **When** the user
   taps "Save Replay", **Then** OBS saves a new replay file and the phone shows a successful
   save confirmation.
4. **Given** the replay buffer is not enabled in OBS configuration, **When** the user taps
   "Save Replay", **Then** the phone clearly shows an error "replay buffer is not enabled in
   OBS" instead of silently doing nothing.

---

### Edge Cases

- OBS↔Host connection lost while live (but phone↔host connection still up): OBS control
  buttons MUST clearly show "OBS disconnected," separate from phone↔host connection state, and
  OBS commands MUST NOT execute silently (they MUST report an error rather than not respond).
- User taps the scene-switch button twice in quick succession (before the first ack arrives):
  the system MUST NOT end up with a button state that disagrees with the actual OBS state once
  both commands have finished processing.
- Two phones are connected and one switches scenes: the other phone MUST update correctly, with
  no state drift.
- OBS shuts down abruptly (e.g., crashes) while the phone app is still open: every OBS-related
  button MUST switch to "unavailable"/disconnected state, not keep showing stale state that
  could mislead the user.
- A scene/source currently referenced by a key is deleted: that key MUST clearly show "no
  longer exists" instead of still displaying as before or erroring when tapped.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST let the user switch the active OBS scene with a single tap on
  the control surface.
- **FR-002**: The system MUST display which OBS scene is currently active on the control
  surface, and MUST auto-update when the active scene changes — whether that change comes from
  the control surface, directly from OBS, or from another control surface connected at the
  same time.
- **FR-003**: The system MUST display the name of each configured scene on the control
  surface, so the user can identify a scene before switching to it. Preview thumbnails are OUT
  of scope for the MVP (see Clarifications).
- **FR-004**: The system MUST let the user toggle the visibility of individual sources within
  a scene.
- **FR-005**: The system MUST let the user mute/unmute individual OBS audio sources, and the
  mute button MUST always show the correct current mute state (including when mute is changed
  from somewhere other than the phone).
- **FR-006**: The system MUST provide fader-style (continuous slider, not just a button) volume
  control for each configured audio source, and the fader MUST reflect the current volume level
  in OBS accurately, including when volume is changed from elsewhere.
- **FR-007**: The system MUST let the user start and stop OBS streaming, and MUST always
  display the correct live/not-live state.
- **FR-008**: The system MUST let the user start and stop OBS recording, and MUST always
  display the correct recording/not-recording state.
- **FR-009**: The system MUST let the user trigger an OBS replay-buffer save when the replay
  buffer is enabled in OBS configuration, and MUST report a clear error if the replay buffer is
  not enabled (it MUST NOT silently ignore the request).
- **FR-010**: The system MUST acknowledge (ack) every OBS control command on the exact button
  that was just pressed: success gets a clear response (e.g., color change/vibration), failure
  shows an error immediately on that same button, per the constitution's Reliability First
  principle.
- **FR-011**: When the host↔OBS connection is lost, the system MUST display an "OBS
  disconnected" state separate from the phone↔host connection state, and MUST prevent or
  clearly flag OBS controls as unavailable until OBS reconnects.
- **FR-012**: When a scene or source is renamed, added, or removed directly in OBS, the system
  MUST auto-update the list and displayed names on the control surface without requiring an app
  restart.
- **FR-013**: If a key currently references a scene/source that has been deleted in OBS, the
  system MUST clearly mark that key as "no longer exists" instead of keeping its old state or
  erroring when the user taps it.
- **FR-014**: The system MUST support controlling exactly one OBS session at a time per host;
  the system is NOT required to provide a UI for managing/switching between multiple
  simultaneous OBS sessions in v1.

### Key Entities *(include if feature involves data)*

- **Scene**: a display state in OBS consisting of a name, a list of sources, their order, and
  whether it is currently active (live) or not. The MVP does not retain a preview image (see
  Clarifications).
- **Source**: an element within a scene (camera, image, text, etc.), with a name and
  visible/hidden state; may belong to multiple scenes.
- **Audio Source**: a type of source that additionally has a volume level (0–100% or dB) and
  mute/unmute state.
- **Stream Session**: OBS's current streaming state (live/not live) and recording state
  (recording/not recording), independent of each other. In v1, each host holds exactly one
  Stream Session corresponding to the single connected OBS session (see Clarifications) — there
  is no list of multiple sessions to switch between.
- **Replay Buffer**: an on/off state (configured in OBS, not configurable from Fridy in v1) and
  the timestamp of the most recent replay save.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The user switches a scene with a single tap and sees the new scene's button flip
  to "live" state in a time that feels instantaneous (under 150ms from tap to button state
  change, under normal LAN/USB connectivity).
- **SC-002**: When a scene, mute, or stream/record state is changed directly in OBS (not via
  the phone), the control surface reflects the new state within 150ms.
- **SC-003**: 95% of OBS control commands (scene switch, mute, fader, start/stop stream,
  start/stop record, save replay) receive a clear success or failure acknowledgment on the
  phone, with no command left "hanging" unanswered.
- **SC-004**: A new user (who has never used Fridy) can correctly switch scenes, mute the mic,
  and start/stop a stream without instructions, relying solely on the UI (measured by a ≥90%
  first-attempt correct-action completion rate).
- **SC-005**: When OBS disconnects and then reconnects during a live session, the control
  surface automatically resyncs the full scene/mute/stream/record state within 5 seconds of OBS
  reconnecting, with no app reload required.

## Assumptions

- This feature's scope is **direct OBS control** actions (scene, source, audio, stream/record,
  replay buffer) as described in the Product Spec; **connection setup** (QR pairing, Wi-Fi/USB
  switching, command queueing when the phone↔host link drops) is assumed to already exist and
  belongs to a separate "Connectivity & Reliability" feature, not redefined here.
- Performance monitoring (bitrate, dropped frames, CPU, elapsed live time) belongs to the
  "Monitoring" (P1) group in the Product Spec and is treated as a separate feature, outside the
  scope of this OBS control feature.
- Fridy uses whatever scene transition is already configured in OBS; v1 does not provide a UI
  to configure transition type/duration.
- OBS is assumed to be running on the host machine with its own remote-control feature already
  enabled when this feature operates; guiding the user through enabling that the first time
  belongs to the onboarding flow, not this spec.
- Specific latency thresholds (150ms for UI response, 5 seconds for auto-resync after a
  disconnect) are reasonable defaults based on standard instantaneous-UI expectations; the
  Product Spec flags these thresholds as "TBD" — the numbers above may need adjusting once the
  team confirms official measurable targets.
- Each scene/source is assumed to have a unique name within the scope of one OBS profile (as is
  how OBS actually works); Fridy does not need to generate its own IDs beyond the names OBS
  provides.
- Scene preview thumbnails, listed as P0 in the Product Spec, were pushed out of MVP scope per
  the Clarifications decision — v1 shows only the scene name. This is a deliberate scope
  reduction from the original Product Spec, worth noting when reviewing overall scope.
