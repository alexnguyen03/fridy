# Fridy — Product Spec

Nov 27, 2026 · @Alex Nguyen

## Overview

Fridy turns a phone into a livestream control deck: one tap to switch scenes, mute the mic,
fire a sound effect, manage chat. Open-source app, extensible via extensions, first release
focused on OBS.

- **Name:** Fridy, pronounced /ˈfraɪ.di/, like "Friday." Friday is the day to game and unwind
  after a work week.
- **Tagline:** *Fridy — every stream feels like Friday.*
- **License:** open source, freemium model (see Freemium section).

## Goals and Out of Scope

V1 wins on the three things users care about most compared to competitors: no dropped
connections, controls that always reflect the real state, and a generous free tier.

**Goals**

1. Use a phone or tablet you already own as the control surface — no dedicated hardware to buy.
2. Full OBS control from v1.
3. Extension architecture from day one, enabling unlimited expansion later.
4. Runs on Windows, macOS, and Linux.

**Out of Scope**

- No support for physical hardware (Stream Deck, Loupedeck, MIDI). Fridy relies solely on phones.
- Not streaming software: Fridy controls OBS, it doesn't replace OBS.
- Not an AI assistant or chatbot.

## Users and Their Problems

The primary user is an OBS streamer who doesn't want to spend ~$150 on Stream Deck hardware
and already has a spare phone or tablet.

| Competitor pain point | Who feels it | How Fridy addresses it |
| --- | --- | --- |
| Wi-Fi drops, app reloads mid-live | Elgato Stream Deck Mobile, Deckboard | USB + Wi-Fi auto-failover, command queueing, clear status reporting |
| Free tier limited to 6 keys, Pro charged monthly | Elgato | Unlimited keys for free |
| Add-ons sold piecemeal (multi-device, icon editor, themes) | Touch Portal | No core features locked |
| Renaming a scene in OBS requires an app restart | Touch Portal | Real-time two-way sync |
| iPad version is just a scaled-up iPhone app | Elgato (legacy) | Dedicated layout for large screens |
| No volume slider, buttons only | Touch Portal | Faders, knobs, widgets |
| Few integrations, Windows-only server | Macro Deck, MATRIC | Built-in OBS support good enough out of the box, runs on all 3 OSes |

## Architecture

&#91;embedded content: Fridy architecture · app, host, OBS&#93;

The phone never talks to OBS directly: every command goes through the Host on the computer.
OBS support itself is implemented as an extension running inside the Host, so Twitch or
YouTube support later is added the exact same way.

## V1 Features (OBS-first)

V1 covers everything an OBS streamer needs during a live session, with no extra extensions
to install.

| Group | Feature | Priority |
| --- | --- | --- |
| Connection | QR-code pairing, LAN auto-discovery of host, USB mode | P0 |
| OBS | Switch scenes, toggle sources, mute/unmute, start/stop stream and record | P0 |
| OBS | Audio mixer with faders, replay buffer, scene preview thumbnail | P0 |
| State | Bidirectionally synced controls: active scene lit up, muted mic shown red, renames update instantly | P0 |
| Monitoring | Bitrate, dropped frames, CPU, elapsed live time; haptic alert when dropped frames exceed threshold | P1 |
| Soundboard | Play audio files, drag-and-drop files onto keys | P1 |
| System | Keyboard shortcuts, launch app/URL, media controls | P1 |
| Layout | Configurable grid size, multiple pages, folders, profiles; dedicated layout for iPad/tablet | P0 |
| Onboarding | Auto-detect OBS and generate a starter deck from existing scenes | P1 |
| Import | Import layout and OBS actions from an Elgato profile; unsupported actions clearly flagged | P2 |
| Data | Config stored as JSON/YAML files, exportable anytime, no forced account creation | P0 |

P0 = must have to ship, P1 = should have in v1, P2 = may slip to v1.x.

## Connectivity and Reliability

Dropped connections mid-live are the most-complained-about failure across the category, so
this is v1's #1 requirement.

1. **Two transports:** Wi-Fi (LAN) and USB. If one drops, it auto-fails over to the other
   with no user action required.
2. **Auto-reconnect:** the client holds session state; on reconnect, full state resyncs
   without reloading the UI.
3. **Command queue:** a button pressed while disconnected is queued, with an expiry so stale
   commands don't run late.
4. **Acknowledgment:** every command gets an ack from the host; on success the key vibrates
   and changes color, on failure the error is shown right on that key.
5. **Status display:** a corner of the screen always shows a connection-status dot and
   latency; a disconnect triggers a warning vibration.
6. **OBS disconnects:** the host auto-reconnects to obs-websocket and reports OBS connection
   state separately from the phone↔host connection state.

**Measurable targets (TBD):** latency from tap to OBS executing the command, reconnect time,
and the rate of lost commands over a long live session.

## Extension System

Every built-in feature, including OBS, is written against the same extension API — the way
VS Code uses its own extension API for its built-in features. This proves out the API from
day one.

**What extensions can add**

| Extension point | Example |
| --- | --- |
| Action | "Ban user," "Turn on Hue light," "Call a webhook" |
| Trigger (event) | Raid happened, dropped frames over threshold, scene changed |
| State | A variable shown on a key: viewer count, now-playing track |
| Phone widget | Fader, chat view, bitrate graph |
| Desktop panel | The extension's own settings screen |

**Requirements**

- Installable from an in-app extension marketplace with one click, no restart required.
- A manifest declares required permissions (read chat, run system commands, network access,
  read platform tokens). The user sees and approves these permissions at install time, like
  browser extensions.
- Extensions run isolated from the host: a crashing or hanging extension must not take down
  Fridy.
- Twitch/YouTube credentials are held by the host. Extensions only call through the host's
  API and never read raw tokens directly.
- A CLI and templates exist for developers to scaffold new extensions, with API documentation.

**Automation:** trigger → condition → action. Regular users get a drag-and-drop builder;
developers write scripts. V1 only needs OBS triggers; Twitch triggers arrive in a later phase.

## Freemium

Everything that runs locally is free; only things that cost money to run on a server are paid.

|  | Free | Paid |
| --- | --- | --- |
| Number of keys, pages, profiles | Unlimited | Unlimited |
| Built-in features and extensions | Full | Full |
| Concurrent connected phones (LAN) | Unlimited | Unlimited |
| Cloud config sync and backup | No | Yes |
| Internet relay (remote mod control) | No | Yes |
| Premium themes | No | Yes |

Principle: no piecemeal add-on sales, no re-locking a feature that was already free. Pricing
and billing model (monthly vs. one-time) are not yet decided.

## Roadmap Beyond V1

Ordered by user value; not yet dated.

1. **V1 — OBS:** the full V1 Features set, stable connectivity, extension foundation.
2. **Twitch:** chat, mod tools (ban, timeout, slow mode), events (follow, raid, sub) as
   triggers, polls/predictions, running ads.
3. **Public extension marketplace:** open to the community for publishing extensions, with a
   permission-review process.
4. **YouTube Live:** chat and events (note: tighter API quotas than Twitch).
5. **Team:** a dedicated deck for mods/co-hosts with limited permissions, remote control over
   the internet (paid tier).
6. **Streamlabs Desktop**, followed by Kick, Facebook, TikTok Live depending on market demand.

## Open Questions

- [ ] Tech stack for the desktop host (Electron, Tauri, or Java/JavaFX) and for mobile (React
  Native, Flutter, or native)?
- [ ] What language are extensions written in (JS/TS?) and how are they isolated (separate
  process, sandbox)?
- [ ] Protocol between phone and host (WebSocket, gRPC) and how does USB mode work on both
  iOS and Android?
- [ ] Source license (MIT, Apache-2.0, GPL)?
- [ ] Pricing and billing model for the paid tier?
- [ ] Specific thresholds for latency and reconnect time?
- [ ] Should a compatibility layer for Elgato plugins be built?
- [ ] Reserve domains and handles: fridy.app, getfridy.com, GitHub org `fridy`.
