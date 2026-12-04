# Release Notes

Facts checked **2026-12-04, 15:38 ET**, for the daily pass since December 3 at 15:40 ET. HTTP/version checks are fresh; browser results below are attributed to their owners, not rerun by the docs gardener.

## Published releases

Release notes and static game builds live in [GitHub Releases](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/releases). All three releases are non-draft, non-prerelease and have a web ZIP and `tuple.json` attached. No 0.1.3 release is listed.

| Version | Published (ET) | Current role |
| :--- | :--- | :--- |
| [0.1.2](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/releases/tag/v0.1.2) | Dec 2, 22:00:30 | Latest and stable root; frozen build `7846600` |
| [0.1.1](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/releases/tag/v0.1.1) | Dec 2, 11:46:12 | Kept rollback release; built `44f69ea`, tag target `0950299` |
| [0.1.0](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/releases/tag/v0.1.0) | Dec 2, 10:22:00 | Kept release; built `c6109d5`, tag target `6c7a7d8` |

Root, `/review/latest/`, `/releases/0.1.2/` and `/review/release/0.1.2/` returned HTTP 200 and report product **0.1.2**, full build commit `78466004896aa5b2e85f691d6e5749bd26d7a7a6`. Root/latest/immutable load `integration-BPSfkvfe.js`. The older immutable copies also returned 200 with their original commits. In `version.json`, `product` is the game version; `version: 1` is the metadata schema version.

## 0.1.2

Published notes describe:

- Updated Friends setup and birthday controls, optional SMS consent and policy links.
- Playback of uploaded music and music shared by friends.
- Improved removed-song handling and playable replacements.
- Theme colours carried into gameplay and the track floor.
- Account-controlled developer diagnostics during play.

**Stable acceptance has an explicit human exception.** After the initial root failure and rollback, the Release Lead promoted the unchanged kept build on December 3 at 08:06 ET. Final root checks passed 163 functional steps, eight screenshot comparisons and every non-load performance metric. Startup load **11954 ms still failed the original 5829 ms reference**. Derrick's 07:58 ET decision accepted only that metric using separate morning medians of 8384 ms for 0.1.2 versus 8656 ms for 0.1.1. It was not a native gate pass or a retroactive change to the frozen runner. Final genuine sign-in passed **8/8**, four each at root and immutable 0.1.2. See [Release process](../operations/release-process.md#release-012).

Known issues retained in the published notes:

- Friend privacy on/off and sharing-category controls are not in this release.
- Email and SMS notification sending remain disabled.
- Chart-generation changes affect newly generated or reprocessed songs, not all stored songs automatically.
- The developer panel is verified in flat play; its published VR display is not verified.

## 0.1.1

- Fixed sign-in return paths on release pages, including VR/browser handoff.
- Added a separate VR Boxing chart without knee strikes and with more time between opposite-hand punches.

Owner-reported root integration passed 135/135, performance passed, and real sign-in passed 4/4 at root and 4/4 at immutable 0.1.1. Published limitations included flat scene changes, first-song preparation delay, per-playlist theme-toggle memory and mouse-only menu access. Later builds do not patch this immutable copy.

## 0.1.0

The first semantic release introduced the shared 3D menu, Frutiger Aqua and Frutiger Aero, daily API playlists with BeatSaver fallback, playlist runs, local Library, webcam wrist and VR menu control, continuous VR menu-to-song handoff and adaptive difficulty. Theme selection is paid-only.

Sign-in worked only on integration review; this disclosed release-specific issue was fixed in 0.1.1, not rewritten into immutable 0.1.0.

## Review and future work

- **Exact internal target, not a release.** `/review/integration/integration.html` now serves corrected build35 `integration-DzzWdjnM.js` (owner-bound assembly `972a9803+`) without a rebuild or root change. This is internal test publication, not a new Derrick review. The directory/default index still serves older B1XsFaTu; version metadata returns 403.
- **0.1.3 remains incomplete.** Build35's real paid Preview passed 128/128 locally; both original-reference screenshot pairs received bounded structural acceptance with nonblocking follow-ups, not exact-pixel or whole-menu acceptance. The genuine recording passed the source/native calibration predicate, but the wrapper retained exit 1 on a separate telemetry assertion. C40 ran no full-game journey. Full genuine-input flat, served guest IWER/domain checks and remaining account/fidelity acceptance are still open. See [Menu design](../architecture/menu-design.md) for the current boundary and next step.
- **Release ledger reconciled, game unchanged.** Assembly correction `a7a96ca7` now records 0.1.2's confirmed released tickets and December 3 stable date. It does not announce a new release.
- **Safe Harbor direction is adopted; execution design awaits approval.** Continue approved 0.1.3 work. Replacement discovery Home and Boxing-to-Pro are a later coupled transition, not shipped changes or a promised 0.1.4 cut. Existing scheduled dailies continue serving. See [current status](../architecture/status-2026-11.md).
- **0.0.x through 0.0.158** were direct website deployments without GitHub Releases. The retained 0.0.158 page uses absolute assets and only works after promotion to root.

Publishing and stable promotion remain separate operations. Standing promotion approval does not authorize unfinished builds; the 0.1.2 load exception required Derrick's separate decision.

## Older Godot builds

The earlier Godot prototype published from `aerobeat-assembly-community`. That work stopped; see the [Godot-era archive](../archive/godot-era/README.md).
