# Welcome to AeroBeat

**AeroBeat** is a browser fitness rhythm game. You stand in front of a webcam and punch or slice targets in time with music. There is nothing to install.

**Play it at [www.aerobeat-workouts.com](https://www.aerobeat-workouts.com).**

New here? Read [AeroBeat status](architecture/status-2026-11.md) first. It is a one-page map of what exists, what is live, what is planned and who owns each part.

---

## What AeroBeat is today

- **Two modes:** **Flow** (slice notes on a 4×3 grid with virtual sabers) and **Boxing** (punches, guards, squats, weaves and optional knee strikes).
- **Camera play:** body tracking runs in the browser with MediaPipe. Video never leaves the device.
- **Songs:** import any Beat Saber map from BeatSaver or a local ZIP. The game converts it to Flow and Boxing charts in the browser.
- **Generated charts:** a service at `api.aerobeat-workouts.com` can make charts for songs with no map. The live game does not call it yet.
- **Daily playlists:** a free daily playlist of 3–4 songs, now read by the released game's 3D menu, with a BeatSaver fallback for guests.
- **Accounts:** sign-in with email or Google is in stable 0.1.1. An optional paid tier, "AeroBeat Premium" ($5/month), includes theme selection; this is not a claim that in-game billing controls have shipped.
- **Released menu and play:** the shared 3D menu, Frutiger Aero and Frutiger Aqua themes, VR gameplay and adaptive difficulty shipped with 0.1.0 and remain in stable 0.1.1. Release tests use emulated headsets; physical Quest acceptance is not implied.

**Review is separate from stable.** [/review/integration/](https://www.aerobeat-workouts.com/review/integration/) serves newer source `963ad1d`, with several feature checks and golden approvals still pending. It is not a published 0.1.2 or the stable root. See [Release process](operations/release-process.md).

## Documentation

### [Technical Architecture](architecture/overview.md)

How the browser game, the chart service and the account system are built. Start with the [overview](architecture/overview.md) and the [repository map](architecture/repository-map.md).

### [Operations](operations/start-work.md)

How AeroBeat work is run: [how to start work](operations/start-work.md), the [verification standard](operations/verification-standard.md), the [release process](operations/release-process.md) and the [recovery runbook](operations/recovery-runbook.md) for when production breaks.

### [Game Design](gdd/concept.md)

The product idea, the two modes and design ideas for later (progression, social, cosmetics). Pages marked "planned" describe ideas, not shipped features.

### [Contributor Guides](guides/contributing_workflow.md)

How to work in the repos, plus choreography notes for Boxing and Flow.

### [BeatSaver Conversion Rules](architecture/beatsaver-flow-v1-conversion.md)

How Beat Saber maps become Flow and [Boxing](architecture/beatsaver-boxing-v1-conversion.md) charts.

### [Godot-era archive](archive/godot-era/README.md)

AeroBeat started as a Godot desktop prototype. That work stopped. Its research and decisions are kept in the archive.

---

## Status

AeroBeat is in public playtesting. As of **2026-12-02, 15:40 ET**, **0.1.1 is the stable game at root and the latest release** (build `44f69ea`). Both 0.1.0 and 0.1.1 are published GitHub Releases with kept playable copies. Public version checks were made at 15:38–15:39 ET. The newer integration review is not a release; see [Release notes](releases/changelog.md), the [release process](operations/release-process.md) and the [status page](architecture/status-2026-11.md).
