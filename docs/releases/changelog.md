# Release Notes

Development evidence covers **December 18 at 3:40 PM ET through December 19, 2026 at 4:02 PM ET**. Published-release HTTP/version observations retain their **December 12, 3:40 PM ET** check date and were not rerun. Browser and staging results below are attributed to their owners, not rerun by the docs gardener.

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

- **Accepted build40 publication, not a release.** `/review/integration/integration.html` now serves `integration-BFXara0H.js`, clean source `faa0ffda`, without changing root/latest. Passive hover/dwell no longer opens Premium; deliberate locked-control selection still does. The default directory remains older B1XsFaTu; version metadata returns 403.
- **0.1.3 was skipped after physical Quest FAIL.** Derrick explicitly skipped it December 5 at 22:53 ET; build40 was never promoted. Coordinator confirmation December 7 at 15:43 ET supersedes the older Quest-pending plan. Run52/57 flat-guest 142/142 remains historical evidence; paid/IWER automation remains unproven, not passing. Later private review moved through 0.1.4 and 0.1.5 to the current 0.1.12 QA candidate below, not a pending 0.1.3 gate.
- **0.1.4 private common-UI review remains historical candidate evidence.** RC1 `integration-BXyB3ftc.js` was served for UI feedback but failed its first Daily Flow song before playback; RC2 is rejected. No normal release or stable promotion follows.
- **December 17: 0.1.12 staged for QA only.** Game `6a896a5c` / `integration-QFupfPMs.js` matched served staging bytes. The frozen candidate retains 0.1.11's 20 component pins and returning-Guest repair, adding the diagnostics guard. A bounded staged Guest emulated-XR menu/Flow Easy Pause/Resume journey passed, with timing-text obstruction and a cursor ring still noted. It replaces 0.1.10 as the QA checkpoint, not stable 0.1.2. No full-workout, physical-device or release acceptance follows.
- **December 19 Latest development, not a release:** Game `f4a4ce77`, Demo `b16e1fa9` and UI `74202977` have eight Guest Settings/Theme Preview comparisons with no independent structural blocker; stale reference/framing follow-ups remain. This supersedes the earlier three-row Settings gap, not signed-in acceptance. Camera menu controls and the phone left Confirm correction have bounded functional evidence; moving-wrist workout, installed Pause and headset checks remain separate. Family/Friends Game wiring is source-only, with unavailable contracts still hidden. Guest Search passed settled filtering; transient overlap is not excluded. Signed persistence and Privacy remain unaccepted. At December 19, 3:51 PM ET the Coordinator cleared only the first totals/test-driver Latest batch, conditional on combined emulated proof and a genuine Guest automatic-Home check before serving. This supersedes the maintenance hold; it is not proof of a new served build or permission for the wider queue. Candidates remain for final QA and Live requires approval. Stable and staged 0.1.12 are unchanged. See [current menu evidence](../architecture/menu-design.md#december-18-current-menu-and-candidate-evidence) for exact sources and remaining gaps.
- **December 14 Latest development, not release notes:** approved Home/Preview/Playing screens entered shared SDK/game intake; Home centers the newest daily and preserves scroll focus. Both Wrist and Confirm remain supported. Owner-installed recorded-webcam checks reached gameplay and the next song (**171/171**); the later **208/208** recorded-camera check verified fresh Header/Settings measurements and explicit Continue, one common countdown, Playing and Pause at the frozen 6:40 PM ET cutoff. These are bounded automation results, not physical webcam, XR or full-playlist acceptance. Shoulder reach and text still need actual Latest review. Human Quest 3 feedback reported freezes, song loading, VR interaction and gameplay-display failures; later bounded title and Level checks supersede the specific clipping observations on their tested builds. See [Menu design](../architecture/menu-design.md) for pinned sources, evidence limits and open acceptance.
- **Release ledger reconciled, game unchanged.** Assembly correction `a7a96ca7` now records 0.1.2's confirmed released tickets and December 3 stable date. It does not announce a new release.
- **Safe Harbor direction is adopted, not shipped.** Home v2/shared-kit design approval does not itself complete the coupled discovery/Boxing-to-Pro transition or authorize an entitlement rollout. Existing scheduled dailies continue serving. See [current status](../architecture/status-2026-11.md).
- **0.0.x through 0.0.158** were direct website deployments without GitHub Releases. The retained 0.0.158 page uses absolute assets and only works after promotion to root.

Publishing and stable promotion remain separate operations. Standing promotion approval does not authorize unfinished builds; the 0.1.2 load exception required Derrick's separate decision.

## Older Godot builds

The earlier Godot prototype published from `aerobeat-assembly-community`. That work stopped; see the [Godot-era archive](../archive/godot-era/README.md).
