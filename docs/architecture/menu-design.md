# Menu Design

This page separates the approved menu target, the released game and current development. The **December 15, 2026 daily pass** covers changes since December 14 at 6:40 PM ET, with owner records through December 15 at 3:32 PM ET. Public release observations retain their December 12 check date; no new deployment check was run. The shared menu shipped in 0.1.0, stable remains 0.1.2, 0.1.3 was skipped, and 0.1.5 is staged for QA only after private 0.1.4 review.

Related: [Themes and theme kit](themes-and-theme-kit.md), [release process](../operations/release-process.md), [current status](status-2026-11.md), [playlists and curation](playlists-and-curation.md).

## Terms

- **Athlete:** a person playing; a guest has not signed in.
- **Free / paid:** current account tiers; the released paid offer is AeroBeat Premium. Pro is the label used in transition proposals, not a new identity system.
- **Personal theme:** the paid athlete's selected menu world. A playlist may bring its own theme.
- **Flat:** the ordinary browser view, normally with webcam input. **VR:** an immersive WebXR session.
- **Round5:** the approved menu design reference, not product version 5 or design revision 5. Its registered design revision is 1.

## What is released

Fresh public HTML/version checks on December 12 at 15:40 ET found **0.1.2**, frozen `7846600` / `integration-BPSfkvfe.js`, at root, latest and immutable 0.1.2. The release includes the shared 3D menu, two themes with paid selection, daily API playlists, Library, playlist runs, hosted flat/VR play, adaptive difficulty and sign-in. 0.1.2 adds uploaded/shared music, Friends setup/birthday/SMS consent, removed-song handling, theme gameplay colours and account-controlled diagnostics.

Keep release-specific limits visible: friend privacy sharing controls are not in 0.1.2; email/SMS sending stays disabled; the developer panel's published VR display is unverified. Playlist-theme memory remains per playlist rather than the original per-athlete target. Do not apply later source changes to kept releases.

The Release Lead records final root 163 functional passes and eight comparisons, plus genuine sign-in 8/8 across root and immutable. Startup load still failed its original reference and was separately accepted by Derrick. These are owner-attributed browser results, not a new docs acceptance run or physical Quest proof.

## Approved design rules

1. **One world:** menu, gameplay and results share one theme world in flat and VR. A screen change does not create a new app, camera or XR session. Only a VR theme swap fades to black; the prototype's flat crossfade is not a production requirement.
2. **Shared gameplay shapes:** themes can set colours, not redefine notes, arrows or equipment.
3. **Paid affordances:** show locked features clearly; only deliberate selection opens Premium, not passive hover/dwell. A lock does not replace authoritative service entitlement checks.
4. **Visible system controls:** fullscreen/Exit VR, Settings and Account remain accessible. No hidden developer tool or mock payment is an athlete feature.
5. **Explicit Play:** selecting a card opens its preview; it never starts the song automatically.

## Screen target and migration

The approved Round5 design, rather than the older December 1 prose alone, governs layout and interaction. The table records the original 0.1.3/0.1.4 cutline; **0.1.3 was later skipped**, so its entries are historical scope, not active release commitments. Historical private 0.1.4 evidence and the December 15 candidate checkpoint are below.

| Screen or behavior | Approved target / current scope |
| :--- | :--- |
| Setup | Webcam/VR choice, framing and real input/calibration readiness. Returning paths reuse the existing session. Approved framing UI does not bypass actual game readiness. |
| Home and preview | First 0.1.3 vertical: Home/search → selected playlist preview → Options → explicit Play. Keep real API content and guest/free/paid routing. Future discovery Home is separate, below. |
| Playlist preview | Songs and duration, Flow/Boxing choice, progress, Options and playlist-theme choice. Automatic difficulty stays available; paid fixed 1–5 uses the existing game/server contract. An unavailable chart shows its real reason, not substituted success. |
| Gameplay and pause | Same-world hosted play; glanceable information, Pause/Music, real Resume/Exit and workout-between-songs option A. Preserve async cancellation and avoid duplicate song advances. |
| Results | Actual completed/partial run data and explicit return; never port prototype fake completion. |
| Settings and Account | Audio/input/comfort/account controls as approved and available; sign-in remains reachable in-headset. A read-only version/build line is explicitly approved for 0.1.3. |
| Friends | Existing controller behavior plus approved privacy/birthday pickup in 0.1.3; common-parts visual port if green, otherwise an explicit later cut. Preserve teen locks and async retirement. |
| My Music / remaining Library | Existing behavior remains reachable. Songs, Add song, My playlists and Shared with me common-parts ports are 0.1.4 scope, not completed 0.1.3 promises. |
| Copyright notices | Complete notice-reader behavior is an approved 0.1.3 pickup; its full common-parts visual port is 0.1.4 scope. No stored-message backfill is implied. |
| Preview Issue | 0.1.3 chooser for offensive, broken, copyright or other; opens the matching allowlisted website form. It is not submission/storage/takedown implementation inside the game. |

### Sign-in and payment

Reuse genuine Cognito callback and device sign-in. In VR, device code/local QR and polling let approval happen on a phone/browser while the world stays active; explicit browser fallback leaves immersive mode. Hosted Stripe/browser handoff remains distinct from a mock payment screen. Do not claim a payment or email-link flow shipped merely because it appears in a design. Consent, rights, age and tier rules remain binding.

## Skipped 0.1.3: historical evidence

The integration owner's December 5 checkpoint identifies frozen **build40**, assembly `faa0ffda` / `integration-BFXara0H.js`. The publication owner checked all 86 files and protected paths; the integration parent accepted publication. Fresh docs HTTP checks confirm BFX at [the exact generated entry](https://www.aerobeat-workouts.com/review/integration/integration.html). The directory/default index still serves older B1XsFaTu and version metadata returns 403. Root/latest remain 0.1.2.

- **Locked controls now require deliberate selection.** Resting a pointer or dwelling over a locked control no longer opens Premium. Deliberate mouse/touch/ray selection still does, and Upgrade remains available. Installed checks verified that guest access was not granted.
- **Run52: installed flat guest flow passed 142/142**, with zero page errors. It used the genuine recorded input and unchanged build40. Natural Between, once-only next-song advance, Pause/Resume, Exit to stopped Results and Back to Home passed in the same app/camera/theme/game world. The owner reviewed the Between/Results screenshots. This is recorded-input functional proof, not a new physical-camera, pixel-fidelity or headset pass.
- **Historical fidelity stays build-bound.** Corrected build35's paid Preview had 128/128 local functional checks and both original-reference comparisons accepted structurally with follow-ups. That is not a fresh build40 paid/IWER or all-nine-anchor pass. Candidate birthday images are also not approved goldens.
- **0.1.3 was skipped December 5 at 22:53 ET after Derrick's physical Quest FAIL. Build40 was never promoted.** This supersedes the earlier 18:35 decision (`4e96d57f`), not merely its remaining gate. Run57 guest-flat's **142/142** stays historical; paid/IWER automation stays **unproven, not passing**. Source: Coordinator confirmation, December 7 at 15:43 ET, resolving the stale Round5 plan. Private 0.1.4 followed that skipped release; the newer 0.1.5 QA checkpoint is below. Build40 is no longer a promotion candidate.

A separate [webcam-capture utility](https://www.aerobeat-workouts.com/review/webcam-capture/) was published for original local WebM recording, with no audio or upload. Its owner verified real served Record→Stop→Download using a recorded fake camera and viewed the screenshots. This proves the utility's download flow, not physical-camera or full-game acceptance. It adds a separate required utility row; partial Preview evidence does not complete the original menu matrix.

## 0.1.4: common UI kit and private next runtime

Derrick assigned the **common UI kit release** on December 5. One `@aerobeat/web-ui/menu-kit` package serves real menus and Home v2 mockups; do not maintain duplicate component implementations. A dedicated **private 0.1.4 review** was served at [the Quest review entry](https://www.aerobeat-workouts.com/review/release/0.1.4/integration.html), also linked from the review directory. That earlier staging was not a GitHub Release, latest/stable promotion or whole-product acceptance; the December 15 0.1.5 QA checkpoint is below. Shared-kit onboarding, Home, Search, Preview, gameplay and utilities are integrated; each screen still needs its own real behavior and visual approval.

Onboarding changes are later-release work: remove Sign In from the Webcam/VR choice and offer it from the main menu after calibration, using the approved mockup. They do not change build40. Home v2 design direction is approved; **Derrick must approve each real in-engine screen before golden locking or release acceptance**. Mockup checks alone are not game proof.

**Historical RC1 observation, checked December 12: `integration-BXyB3ftc.js`.** The docs HTTP checks then confirmed the entry and directory alias; metadata returned 403. RC1 was published for UI feedback, not gameplay acceptance. Its recorded December 11 check failed the first Daily Flow song, Primo Victoria, at client PCM validation before playback; the other three were not attempted on RC1. Stable/latest/immutable releases and skipped build40 are unchanged. Download success and prior-build passes do not make this candidate playable.

**The automatic Latest pipelines are different artifacts.** The pipeline combines menu-integration + UI for latest-game, and menu-layouts + UI for latest-ui. Neither is `/review/latest/`, the stable release alias. Lead467's December 13 run `20261213-225920-game` reports **287 checks / 0 failures** on game `2848917e` / UI `afc7ed88`, including four sequential BeatSaver metadata responses and a second B-button Pause. This is journey evidence, not Home/Preview design approval. Automated webcam steps use recorded input and a reused T-pose still, not fresh human motion. Moving review pages do not replace RC1, stable or the frozen Home WIP.

**Historical older-review results, not current-candidate recertification:** returning VR Preview passed **93/93** with advancing audio and no MediaPipe requests; Mirror/Speed passed **247/247**. A stronger Mixed check passed **51/51**, rendering source-bound Flow → Boxing → Flow with at least 30 song-seconds of actual Boxing. No Boxing-hit, full-daily or physical acceptance follows. The knee check's 67/67 native assertions proved spawned drops and a hit/miss, but **Derrick rejected its visuals**: cues popped in rather than approaching along the lane. Required repair is ordinary lane travel, hollow inner top-row PREP rings and bottom-row 12-point STRIKE starbursts tilted toward the athlete, arriving together at authored hit time in both modes. Native success does not override that visual FAIL.

**Later candidate evidence does not recertify RC1.** RC2 was separately staged and rejected after real Quest setup/input failures and a reproducible first-song audio-clock failure; do not promote it. A later diagnostic completes the first song, then meets a second-song server-generation error. That diagnostic's byte observer failed, so it is not fresh original-byte proof. RC4 has a relayed human Quest 3 single-click/calibration pass and reviewed recording, not natural all-four-song, complete audio or golden acceptance. The latest consolidated source still needs its own actual-artifact review.

**Explicit calibration must take a fresh measurement.** Saved browser-local VR/webcam measurements remain separate and are not account metrics. December 14 source forces the ceremony from all five calibration headers. At the 6:40 PM ET cutoff, Lead467 records installed game `933ab006` / SDK `e65d844d` at **208/208** recorded-camera steps: Header and Settings each required a new measurement and explicit Continue; only the common countdown appeared before Playing and Pause. This is not physical-camera or XR proof. Both Wrist and Confirm remain available. SDK `e65d844` projects Confirm from each shoulder's measured reach and restores Setup/calibration text roles, but actual shoulder reach and remaining text contrast still need Latest review. See the current [input policy](vr-and-webcam-input.md).

**Performance remains unaccepted.** R16's sorting change was dropped: it did not improve elapsed preparation on both Quests and graph delivery slowed. Retained R15's narrow transport gain and all earlier R10 timings are historical, not measurements of RC1 or the latest source. No new startup/frame-budget pass follows from UI, audio or calibration repairs.

**Approved Home/Preview/Playing screens have entered the shared SDK and real-game intake.** Home uses one stable hero and a cover carousel. The host supplies date ordering: the newest daily starts centered, older dailies sit to its right, and updates preserve scroll focus. Catalog metadata requests are sequential rather than an unbounded batch. Root still owns real data and navigation; mock playlists do not prove discovery content or completion tracking. The carousel permits neighboring cards to be tappable, so the native driver now chooses the live card nearest the midpoint rather than assuming only one target. A native Seated toggle reversal check passed **223/0** on December 13; the earlier runner timing assumption was corrected, not a UI regression. Current mock `db06b070` still has genuine Pause-title/Level clipping findings; its exit/camera subset is **159/160**, not full acceptance.

**Gameplay visuals still need real review.** Approved Playing screens are in the shared SDK, but this is not final HUD acceptance. December 14 Quest 3 feedback reports Great/Miss words only on the right and in the water, missing between-song workout stats, visible gameplay rays and difficult carousel dragging. Earlier reviewer preferences and source layout adjustments do not clear those observed problems or prove populated values, cue clearance and headset readability.

**Real Preview and Pause now have bounded local evidence.** A reviewed original-provider Preview movie shows Play, advancing stream time, Stop and Close on Root `e476fa84` / UI `8a8b502`; it does not prove physical audibility or every cleanup path. Missing provider previews stay hoverable but selection-disabled, with an optional reason supported by the host (`16633523`, UI `c5dbdea`). Nine disabled-audio clauses pass in the mock, while three separate text-fit failures remain. That mock used the fallback “Preview” hover; a supplied reason was not exercised. A later recorded-webcam/mouse guest movie proves Flow/Easy, audio-clock suspension during Pause, Resume and manual Exit → Results → Home. It is partial play, not natural completion, gesture, VR, Boxing or physical acceptance. The paid natural-playlist capture was interrupted for migration and must not be counted as passed.

**Webcam startup has a bounded installed recheck, not full-playlist acceptance.** After Derrick's December 14 report that countdown/audio never reached gameplay, Lead467 records **171/171** on game `1c5d0581` / SDK `2b9d1e2b`: recorded-webcam Setup → centered daily → Preview → Play → HUD at 12 seconds, natural song end and next-song advance. This does not prove physical webcam use, listening, hits or a full playlist. Duplicate flat prototype countdown was reproduced on `7b701bf1`; the 6:40 PM ET installed recheck above verifies correction `933ab006` shows only the common countdown.

**Remaining acceptance:** December 14 human Quest 3 feedback reports early freezes, a final-song load failure, Auto staying on Easy, missing stance cues and disorienting lane switches. VR Search/filter and drag behavior also need repair. Full Daily all four songs plus the cached regression, high-energy performance, current controller/webcam behavior and final visuals remain open. Prior knee visual rejection is not cleared by native assertions. An item is done only when usable on both Latest UI and Latest game; internal checks alone mean in progress. Nothing here authorizes stable promotion or a whole-product pass.

## December 15: current menu and candidate evidence

**Newer private 0.1.4 was staged before 0.1.5.** Lead467's December 15, 12:31 PM ET checkpoint records `d9f87cd4` / `integration-BWZTcaEM.js` verified against the served version/index/bundle. Later recorded-webcam and emulated-VR journeys passed on that artifact, while performance review remained unresolved. The December 11 first-song failure above belongs to RC1, not every 0.1.4 candidate; none of this establishes physical Quest, audible or stable acceptance.

**0.1.5 is staged for QA only.** At 3:32 PM ET, Lead467 records served index, version and `integration-CN1Wj_OZ.js` matching the local build. The build uses game `6a341cc4` / SDK `9fdab48`. Full release checks and paired native XR measurements were still pending; neither staging nor advancing audio clocks proves audible sound, physical Quest acceptance or stable promotion. Earlier 0.1.4 results remain bound to their own artifacts.

**Latest UI is converging on the common menu, not keeping parallel legacy screens.** Source restores common Friends and Home social content, mounts the shared Coming Soon screen for Lobby, routes Theme from Account, and retires standalone Music, Discovery and Feedback screens plus obsolete Settings routes. Workout-only cold links and empty confirmation dialogs are excluded from cold navigation; in-session workout routes remain separate. These are source changes, not blanket installed acceptance. Friends was restored after an earlier removal; it is not simply retired.

**Home and Preview now have a public daily source on Latest UI.** Menu-layouts `252227fd` reads the game's public daily playlist only on the Latest UI route; standalone design reviews remain offline. Shared SDK `dd354f3` also brings Library onto Search's field, filters and result grid. The intended return path retains each screen's query, filters and position. Owner adapter checks returned real Daily, Popular and For You data, but the combined Library feeds, artwork, Preview navigation and return state still need installed review on both Latest hosts. Source tests and returned API records do not prove rendering.

**Mouse is a menu-only option, with incomplete persistence proof.** Owners observed both Latest hosts reaching Home without camera requests and showing the expected workout restriction. The installed Close repair kept Home idle for 1.8 seconds. Latest game still forgot Mouse on reload before reset; a local correction passed focused checks but had not yet been reverified installed. Emulator/reset links returned to setup through refresh. These checks do not establish webcam readiness or workout play. Earlier Search testing also isolated grip scrolling failure while trigger scrolling worked in an emulated Quest; physical/controller acceptance remains open.

**Latest pages must not display build or E2E status labels.** Pipeline source `74894604` removes those athlete-facing labels from both Latest pages while retaining emulator access and machine-readable build/test metadata. Older pipeline README/banner descriptions are superseded by this source change; a developer or draft label is not an acceptable Latest UI design outcome. This docs pass did not inspect the installed pages.

## Design truth and approval limits

Round5 source **`810b438a658032a76ecb5c4f4aae176bb31f3aec`**, design bundle `index-CCDNW_zl.js`, registration `c93d58d`, is the consumed reference. Registration specifies **structural** fidelity, provisional approval maturity, flat 1600×1000 and IWER 1280×800. The corrected paid Preview now has the registered Canvas/geometry/token and screenshot/diff/metric set; remaining anchors still need their own evidence. Design-review passes are not production passes; source tests are not visual acceptance. The Options reference recipe was corrected to **Fixed3** on December 3 without changing design bytes; genuine paid functional coverage still requires Fixed1–5.

The owning integration plan retains all three golden families and nine anchors. Candidate screenshots and partial comparisons are not human-approved goldens or whole-menu completion.

## Safe Harbor transition is separate

Derrick adopted the product direction on December 3. Stop new company curation, keep existing scheduled dailies serving and leave the proposed shared song store inactive. December 5's shared-kit/Home v2 approval advances the UI design; it does not itself deploy the separate entitlement/discovery transition.

A replacement discovery Home (Popular / For You / Newest / Top Rated) and revised game Free/Pro access remain a separately agreed transition. The service owner records [December 15 public discovery API delivery](generated-chart-service-api.md#december-15-public-discovery-and-playlist-descriptions), including guest/Free archive access and the For You composer; that is not completed game-screen or entitlement delivery. **Boxing moves to Pro only in the same release as that Home.** Current stable Boxing/theme entitlements are not changed by this document. The shared-kit plan now registers the approved Home v2 design direction, but real-screen approval, game quotas and the coupled entitlement rollout remain separate delivery gates. Do not treat that plan as proof the entire transition is implemented or as a legal guarantee. Existing Round5 references remain binding for unchanged screens.

## Sources

- December 15 owner checkpoints: menu-integration `.plans/2026-12-11-shared-screens-release-candidate.md`, 3:32 PM ET staged 0.1.5, 12:31 PM ET staged 0.1.4 `d9f87cd4` / `integration-BWZTcaEM.js` with 1:29/1:40 PM ET bounded journeys and performance limits, and 2:56 PM ET installed Mouse Close result; UI `.plans/2026-12-08-shared-menu-screens.md`, 3:24 PM ET reset checks, 3:13 PM ET `dd354f3` Library handoff and 12:41 PM ET grip/trigger evidence. Timestamped checkpoints identify the inspected records; mutable plan line numbers may move.
- Latest UI source in menu-layouts (inspected via `.demo467`): `267202bb` Friends/Home restoration; `4c01eb6b` Account/Theme; `4a12e497` retired standalone screens; `c174efbc` shared Lobby; `2f7ad532` / `bfc885ab` cold-route guards; `252227fd`, `design/menu-layouts/src/daily.js` and Home/Preview adapters, public daily source.
- Latest-pipeline `7489460407dcd3fc1e57f3b0c1578c961da20e6a`, `scripts/latest/watch.sh` and `scripts/latest/xr-emulator/loader.js`: remove visible build/E2E labels, retain emulator link and machine-readable metadata. Source change, not a fresh installed-page check.

- Coordinator confirmation December 7 at 15:43 ET: Derrick skipped 0.1.3 December 5 at 22:53 ET after physical Quest FAIL; build40 never promoted. This supersedes menu-integration `.plans/2026-12-02-round5-real-menu.md` and its earlier Quest-only decision `4e96d57f`, plus `.plans/2026-12-05-013-quest-check.md` and `.plans/2026-12-05-common-ui-kit-014.md`, private boot-fix source `eb72730c` / delivery `d030a5ab`. Corrected35 comparison remains historical at `.ui-fidelity/evidence/round5-9d78-preview/corrected35/README.md`.
- Menu-integration `.plans/2026-12-11-shared-screens-release-candidate.md`, December 14 checkpoints through 6:40 PM ET: `2848917e` sequential catalog/287-check run; `1c5d0581` recorded-webcam startup and natural advance; `933ab006` / SDK `e65d844d` recorded-camera 208/208 fresh Header/Settings calibration and single-countdown recheck; driver `0ff341c9`.
- Menu-layouts `.plans/2026-12-11-home-preview-revision.md`: December 13 Seated reversal 223/0 and December 14 centered-card driver `db06b070`. UI `.plans/2026-12-08-shared-menu-screens.md`: approved SDK intake `3975a47`, Home ordering `2b9d1e2`, shoulder-reach/text changes `e65d844` and remaining mock clipping.
- Assembly `.plans/2026-12-14-quest3-playtest-feedback.md`: Derrick's Quest 3 test around 1:00 PM ET and webcam test around 3:20 PM ET; reports and wanted behavior, not repaired acceptance. Earlier R15/R16 measurements remain historical.
- Latest-pipeline `20567f36`, `.plans/2026-12-11-latest-pipeline.md` and `scripts/latest/README.md`; actual public latest-game/latest-ui metadata and status checked December 12 around 15:41 ET. Historical December 12 results were game 68/3 and UI 206/12; the December 13 owner results above supersede those game journeys and add separately scoped UI coverage. Reused-still/IWER evidence is not physical or release acceptance.
- Prior December 9 boundaries: `.plans/2026-12-08-daily-quest-p0.md`, `.plans/2026-12-09-webcam-menu-pointer.md` (`68767ece`), `.plans/2026-12-09-webcam-playability-binding.md` (`a5b703db`), `.plans/2026-12-09-vr-hit-haptics.md` (`c6d0d570`); seekable proof delivery `947ae810`.
- Prior menu-integration P0 records: `.plans/2026-12-07-workout-entitlements-p0.md` (`aed0f43a` / `8319f8ff`) and `.plans/2026-12-07-daily-playlist-p0.md` (`e69448cd` / `931146c3`), exact private installed checks and explicit remaining scope.
- Menu-layouts `.plans/2026-12-01-menu-design.md`, registered source `810b438` / docs `c93d58d` as consumed by integration.
- Release-tooling `.plans/2026-12-02-release-0.1.2.md`, completed stable acceptance and explicit load exception.
- Assembly `.plans/2026-12-03-safe-harbor-execution.md`, December 3 12:22 ET: adopted direction, pending execution approval.
- Actual GitHub Releases and public HTML/version checks, December 12 at 15:40 ET. Canonical assembly's dirty/diverged checkout was not switched or treated as current deployment authority.
