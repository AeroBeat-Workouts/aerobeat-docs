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

**December 26 Latest development is not a stable rollout.** December 25's **3:46 PM ET** installed checks cleared the loaded-artwork Search arrow defect on `BmLe_eBu`; long-description scrolling passed separately. Newer installed phone Library, Time and visible-cover checks retain their own bundles. The latest installed checkpoint, December 26 at **10:48 AM ET**, is Assembly `315b1cf87`, UI `2135851`, bundle `tHogg2ub`: four served matches, Guest and short silent emulated Flow passed. Preview was restacked at 3:32 PM ET but is **not installed**; Fever and later screens remain queued. Radio was explicitly authorized and published on Latest December 25, with Guest locks and a genuine Pro API check, not signed installed browser playback/stat/badge acceptance. Synthetic Results/Account, webcam, equipment, hazard and theme checks are build-specific, not physical, audible or full signed workout acceptance. Earlier `e4ba33dd` signed four-song daily/history credit and physical Quest 2 AR/menu timings stay on their older builds; Search/Library still exceeded 50 ms there. Demo remains `79957cc5`, stable 0.1.2 and QA-only 0.1.12 unchanged. Latest development is not `/review/latest/`, the stable release alias. See [Menu design](architecture/menu-design.md#december-18-current-menu-and-candidate-evidence) and [Release process](operations/release-process.md).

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

AeroBeat is in public playtesting. The **December 26 development-only pass**, covering December 25, 2026 after 3:40 PM ET through December 26 at 3:40 PM ET, did not rerun release checks. Public observations from **December 12 at 3:40 PM ET** show **0.1.2 at root, latest and its kept copy** (build `7846600`). GitHub lists 0.1.0, 0.1.1 and 0.1.2, not 0.1.3. The Release Lead records 163 root functional passes, eight screenshot comparisons and final genuine sign-in 8/8; startup load still failed its original reference and was accepted separately by Derrick. These are attributed browser results, not a fresh docs browser run. See [Release notes](releases/changelog.md), [release process](operations/release-process.md) and [status](architecture/status-2026-11.md).
