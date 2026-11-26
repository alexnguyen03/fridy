<!--
Sync Impact Report
Version change: (template) → 1.0.0
Modified principles: n/a (initial ratification)
Added sections:
  - Core Principles: I. Reliability First (Non-Negotiable), II. Extension-First Architecture,
    III. State Fidelity, IV. Freemium Fairness, V. Local-First Data Ownership,
    VI. Cross-Platform Parity
  - Technology & Security Constraints
  - Development Workflow & Quality Gates
  - Governance
Removed sections: none (placeholders only)
Templates requiring follow-up: none — plan/spec/tasks templates already reference the
  constitution generically and do not embed stale principle names.
Follow-up TODOs:
  - TODO(RATIFICATION_DATE): set to the date of "Fridy — Product Spec.md" (2026-11-27), the
    first written record of these principles. Confirm with project owner if an earlier date
    should be used instead.
-->

# Fridy Constitution

## Core Principles

### I. Reliability First (NON-NEGOTIABLE)
A dropped connection during a live stream is the single most-cited failure mode of
competing products and is the project's top priority to eliminate.

- The phone-to-host link MUST support at least two transports (Wi-Fi/LAN and USB) and MUST
  fail over between them automatically, without requiring user action.
- The client MUST hold session state across a disconnect and MUST resynchronize full state
  on reconnect without reloading or flashing the UI.
- Commands issued while disconnected MUST be queued with an expiry, so stale commands are
  discarded rather than executed late.
- Every command MUST be acknowledged by the host; success MUST be confirmed on the
  originating control (e.g., haptic + color change) and failure MUST be surfaced on that
  same control immediately.
- Connection state (phone↔host) and OBS connection state (host↔OBS) MUST be tracked and
  displayed separately — one failing must never be reported as the other failing.
- Any feature that touches the transport, reconnect, or command-delivery path MUST ship
  with a test or manual verification plan for forced-disconnect and reconnect scenarios
  before merge.

### II. Extension-First Architecture
Built-in functionality is not special-cased; it is proof that the extension API works.

- Every feature, including the built-in OBS integration, MUST be implemented against the
  same public extension API available to third-party developers. There is no private,
  higher-privilege internal API.
- Extensions MUST run isolated from the host process; a crashing or hanging extension MUST
  NOT crash or hang the host or other extensions.
- Extensions MUST declare required permissions (chat read, system command execution,
  network access, platform token access) in a manifest, and the user MUST see and approve
  these permissions at install time.
- Platform credentials (Twitch, YouTube, etc.) are held exclusively by the host. Extensions
  MUST access platform functionality only through host-mediated API calls and MUST NOT
  receive raw tokens.
- Installing or removing an extension MUST NOT require restarting the app.

### III. State Fidelity
Controls that lie about reality are worse than no controls at all — this is a named
competitor failure (Touch Portal requiring a restart after an OBS scene rename) that Fridy
MUST NOT repeat.

- Every control that reflects OBS or system state (active scene, mute state, stream/record
  status, scene/source names) MUST update bidirectionally and in real time: a change made
  in OBS directly, or by another client, MUST be reflected on the control within the same
  latency budget as a locally-initiated command.
- Renaming or restructuring scenes/sources in OBS MUST NOT require an app restart or manual
  resync to take effect in the UI.

### IV. Freemium Fairness
Monetization funds only what costs the company money to run; it never re-locks
functionality already offered for free.

- Everything that runs entirely on the user's own devices (local control, unlimited keys,
  pages, profiles, and LAN-connected devices, and the full built-in/extension feature set)
  MUST remain free, without limits, indefinitely.
- Paid tiers MAY cover only server-dependent costs: cloud config sync/backup, internet
  relay for remote control, and premium themes.
- A feature available for free MUST NOT be moved behind a paywall in a later release.
- Features MUST NOT be sold piecemeal as individual add-ons (e.g., "pay per extra device"
  or "pay per icon pack"); paid tier is a single, clearly bounded offering.

### V. Local-First Data Ownership
Users own their configuration, not the vendor.

- Deck layouts, profiles, and settings MUST be stored in a human-readable file format
  (JSON or YAML) on the user's machine.
- Users MUST be able to export their full configuration at any time, through an explicit,
  documented action.
- No feature in the free tier MAY require creating an account. Account creation, if ever
  required, is permitted only for paid, server-dependent features (Principle IV).

### VI. Cross-Platform Parity
Fridy's pitch is "use the hardware you already have" — that promise fails if the host
only runs where it's convenient to build.

- The host application MUST run on Windows, macOS, and Linux with equivalent feature sets.
  A feature that cannot be supported on one OS MUST be explicitly called out, not silently
  dropped.
- Fridy MUST NOT require dedicated physical hardware (Stream Deck, Loupedeck, MIDI
  controllers); any phone or tablet with the app installed is a complete control surface.
- Tablet-class screens (e.g., iPad) MUST get a layout designed for their size, not a scaled
  phone layout.

## Technology & Security Constraints

- Extension sandboxing and the permission-manifest model (Principle II) apply to every
  extension regardless of whether it ships with the app or is installed later from a
  catalog; there is no "trusted by default" extension tier before the public extension
  marketplace (see spec roadmap) ships its own review process.
- Any new integration point (new platform, new transport, new automation trigger type)
  MUST be evaluated against Principles I (reliability), II (extension isolation), and III
  (state fidelity) before being added to the built-in feature set.
- Observable telemetry (bitrate, dropped frames, CPU, latency, reconnect time, command-loss
  rate) referenced in the product spec's reliability goals MUST be measurable in the
  running app, even before specific numeric thresholds are finalized.

## Development Workflow & Quality Gates

- Every feature spec, plan, or task set MUST state which Core Principles it affects and how
  it satisfies them; "not applicable" is acceptable but MUST be stated explicitly, not
  omitted.
- Changes to the transport/reconnect layer, the extension host/sandbox boundary, or the
  permission model require explicit sign-off referencing the relevant principle(s) above
  before merge, given their non-negotiable status.
- Complexity that cannot be justified against a Core Principle (e.g., adding a dependency,
  a new privileged code path, or a new paywalled surface) MUST be flagged in review rather
  than merged silently.

## Governance

This constitution supersedes conflicting guidance in other project documents for matters of
principle; product-spec documents (e.g., "Fridy — Product Spec.md") remain the source of
feature scope and detail, but MUST NOT contradict the principles here without an amendment.

**Amendment procedure**: Amendments are proposed via `/speckit-constitution`, must state the
principle(s) added, removed, or redefined, and must update the version per the policy below.
A Sync Impact Report (HTML comment at the top of this file) MUST accompany every amendment
and is expected to be cleared before the amendment is committed to version control.

**Versioning policy** (semantic versioning for governance text):
- MAJOR: backward-incompatible removal or redefinition of a principle.
- MINOR: a new principle or materially expanded section added.
- PATCH: wording, clarification, or non-semantic fixes.

**Compliance review**: Specs, plans, and task lists produced by other Spec Kit commands
should be checked against these principles during `/speckit-analyze` and before
`/speckit-implement` begins execution.

**Version**: 1.0.0 | **Ratified**: 2026-11-27 | **Last Amended**: 2026-11-27
