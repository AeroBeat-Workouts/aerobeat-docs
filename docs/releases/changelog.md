# Release Notes

Facts on this page are as of **2026-12-02, 15:40 ET**.

## Published releases

Release notes and downloadable static game builds live in [GitHub Releases on AeroBeat-Workouts/aerobeat-web-assembly](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/releases). Both releases below are published, not drafts or prereleases. Each has a web ZIP and `tuple.json` attached.

| Version | Published (ET, 2026-12-02) | Current role |
| :--- | :--- | :--- |
| [0.1.1](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/releases/tag/v0.1.1) | 11:46:12 | Latest release and stable root; built commit `44f69ea`, tag target `0950299` |
| [0.1.0](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/releases/tag/v0.1.0) | 10:22:00 | Kept release, formerly stable; built commit `c6109d5`, tag target `6c7a7d8` |

Public checks at 15:38–15:39 ET found HTTP 200 at root, `/review/latest/`, both `/releases/<version>/` copies and both `/review/release/<version>/` staging copies. Root, latest and immutable 0.1.1 report product **0.1.1** and build `44f69ea` in `version.json`. Immutable 0.1.0 reports **0.1.0**, build `c6109d5`. Tags identify release records; deployed stamps identify built source.

## 0.1.1

- Sign-in now works on release pages, on the computer and in VR, using a shared callback that returns to the requested page.
- VR Boxing uses a separate chart without knee strikes and with more time between left and right punches.

The Release Lead records root integration 135/135 and performance passing, plus the bsgen/API Lead's real sign-in journey 4/4 at root and 4/4 at immutable 0.1.1. These are reported release checks, not a new browser run by the docs gardener. See [Release process](../operations/release-process.md#release-011) for evidence and limits.

### Known issues in 0.1.1

The published notes retain these limits:

- VR testing is emulated-headset evidence, not a claim of physical Quest acceptance for this release.
- "Play in this playlist's theme" is remembered per playlist, not once per athlete.
- Mouse-only menu control is still allowed; a webcam or VR requirement is deferred.
- In 2D, songs still open in their own view rather than inside the menu's scene.
- The first song can take a few seconds to download and prepare.

## 0.1.0

The first semantic release introduced the 3D menu, Frutiger Aqua and Frutiger Aero themes, API daily playlists with BeatSaver fallback, playlist runs, downloaded-song Library, webcam wrist and VR menu control, a continuous VR menu-to-song session, smoother VR spawning, adaptive difficulty and sign-in entry points. Theme selection is paid-only.

**Release-specific known issue:** sign-in worked only on the integration review page; guest play and BeatSaver fallback worked elsewhere. This was disclosed in 0.1.0's published notes and fixed by 0.1.1. The immutable 0.1.0 build is not patched in place. Other listed limits are the same as those above.

## Staging and older builds

- **Newer integration work is review-only.** `/review/integration/` serves bundle `integration-DFFb80pa.js`, identified by its owner as source `963ad1d`. Its 15:36 ET checkpoint reports core 121/121 and My Music 53/53, but only 11/15 acceptance rows complete. Several feature checks and human golden approvals remain pending. The plan targets 0.1.2 at 22:00 ET; GitHub lists no published 0.1.2 at this pass. Do not confuse that review page with root or latest.
- **0.0.x through 0.0.158:** legacy direct website deployments, without GitHub Releases or formal release notes. 0.0.158 is no longer stable; it is retained as a rollback copy. Its kept page uses absolute assets and works only after promotion to root.

Releasing and stable promotion are separate operations. Derrick's standing approval of 2026-12-02 10:50 ET permits fully gated releases to be promoted during rapid iteration; it does not promote unfinished review builds. See the [release process](../operations/release-process.md) and [status page](../architecture/status-2026-11.md).

## Older Godot builds

The earlier Godot prototype published from `aerobeat-assembly-community`. That work has stopped; see the [Godot-era archive](../archive/godot-era/README.md).
