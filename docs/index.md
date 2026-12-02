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
- **Daily playlists:** a free daily playlist of 3–4 songs for everyone. The server side is live; the game reads it only in the menu integration build so far.
- **Accounts:** sign-in with email or Google, and an optional paid tier, "AeroBeat Premium" ($5/month). Built on the server; not yet in the game's menus.

**Built, not yet live:** a 3D menu with swappable themes (Frutiger Aero and Frutiger Aqua) in front of the real game, viewable at [/review/integration/](https://www.aerobeat-workouts.com/review/integration/); VR gameplay on Quest; and the athlete score that picks chart difficulty for you. All three are in the release 0.1.0 candidate. As of 2026-12-02, 0.1.0 has not passed its release checks and is not published; see [Release process](operations/release-process.md#release-010).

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

AeroBeat is in public playtesting. The current public game is version 0.0.158. The next release, 0.1.0, will be the first under the new [release process](operations/release-process.md). Features change often; the [status page](architecture/status-2026-11.md) is the best summary of what is real today.
