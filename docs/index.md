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
- **Accounts:** sign-in with email or Google is in stable 0.1.2. An optional paid tier, "AeroBeat Premium" ($5/month), includes theme selection; this is not a claim that in-game billing controls have shipped.
- **Released menu and play:** the shared 3D menu, Frutiger Aero and Frutiger Aqua themes, VR gameplay and adaptive difficulty shipped with 0.1.0 and remain in stable 0.1.2. Release tests use emulated headsets; physical Quest acceptance is not implied.

**Review publication is separate from release.** Stable remains **0.1.2**. Derrick skipped **0.1.3** after a failed physical Quest check; frozen build40 was never promoted. The December 17 owner checkpoint records **0.1.12 staged for QA only**, with a bounded Guest emulated-XR menu and Pause/Resume check. It is not a release, full-workout pass or physical-device acceptance.

**December 30 Latest development is not a stable rollout.** Installed Latest Game is Assembly `fbb6a9afe`, UI `91dbfc872`, entry `D6S0ch0P`, published at **2:49 PM ET** with 355 package matches, six served checks and pause cleared. Its turn-approach repair passed 9/9 silent emulated-VR checks, not physical Quest or full-Daily acceptance. Separate installs delivered summary accuracy, account/history/bookmarks, calibration and VR recovery changes; earlier pending signed Boxing Good/Great/Miss and interrupted-recovery checks passed on `BL5NeCJS`, not the newest bundle. Camera controls/Experiments `01557b706` / UI `eb909fabb`, `DODbb2dG`, remains **staged, not installed**, pending wrist evidence, fresh review and separate GO. Broad tests remain failed: supplier 24/26, later failed stages and heap exhaustion are not a green suite. December 30's 20/20 Daily workouts (80 song rows) belong to `Ch4GcN3m`; December 29's 20/20 belong to `CsbG4KRA`. Neither transfers to installed or staged Latest. Stable 0.1.2, QA-only 0.1.12 and Demo `79957cc5` are unchanged; 0.1.13 preparation, RC and Live remain held. Physical input/audio, Quest performance and current-build full workouts remain separate. Latest development is not `/review/latest/`, the stable release alias. See [Menu design](architecture/menu-design.md#december-30-current-menu-and-candidate-evidence) and [Release process](operations/release-process.md).

**Product direction is changing, not already shipped.** Safe Harbor direction is adopted: no new company-curated playlists; existing scheduled dailies keep serving. Replacement discovery Home and Boxing-to-Pro must arrive together in a separately approved transition. The common-kit/Home v2 design is now approved for implementation, not shipped; separate entitlement rollout is not implied. Current released features and theme entitlements remain in place.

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

AeroBeat is in public playtesting. The **December 30 development-only pass**, covering event times after December 29, 2026, 3:40 PM ET through December 30 at 3:40 PM ET regardless of record time, did not rerun release checks. Public observations from **December 12 at 3:40 PM ET** show **0.1.2 at root, latest and its kept copy** (build `7846600`). GitHub lists 0.1.0, 0.1.1 and 0.1.2, not 0.1.3. The Release Lead records 163 root functional passes, eight screenshot comparisons and final genuine sign-in 8/8; startup load still failed its original reference and was accepted separately by Derrick. These are attributed browser results, not a fresh docs browser run. See [Release notes](releases/changelog.md), [release process](operations/release-process.md) and [status](architecture/status-2026-11.md).
