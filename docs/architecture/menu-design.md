# Menu Design

This page separates the approved menu target, the released game and current development. Development facts updated for the **December 13, 2026 daily pass**, since December 12 at 3:40 PM ET. Public release observations below retain their December 12 check date; no new deployment check was run. The original December 1 design is no longer an accurate implementation inventory: the shared menu shipped in 0.1.0, stable remains 0.1.2, 0.1.3 was skipped, and current review work is private 0.1.4.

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

The approved Round5 design, rather than the older December 1 prose alone, governs layout and interaction. The table records the original 0.1.3/0.1.4 cutline; **0.1.3 was later skipped**, so its entries are historical scope, not active release commitments. Current private 0.1.4 evidence is below.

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
- **0.1.3 was skipped December 5 at 22:53 ET after Derrick's physical Quest FAIL. Build40 was never promoted.** This supersedes the earlier 18:35 decision (`4e96d57f`), not merely its remaining gate. Run57 guest-flat's **142/142** stays historical; paid/IWER automation stays **unproven, not passing**. Source: Coordinator confirmation, December 7 at 15:43 ET, resolving the stale Round5 plan. The current candidate is private 0.1.4, pending Derrick's Quest recheck; build40 is no longer a promotion candidate.

A separate [webcam-capture utility](https://www.aerobeat-workouts.com/review/webcam-capture/) was published for original local WebM recording, with no audio or upload. Its owner verified real served Record→Stop→Download using a recorded fake camera and viewed the screenshots. This proves the utility's download flow, not physical-camera or full-game acceptance. It adds a separate required utility row; partial Preview evidence does not complete the original menu matrix.

## 0.1.4: common UI kit and private next runtime

Derrick assigned the **common UI kit release** on December 5. One `@aerobeat/web-ui/menu-kit` package serves real menus and Home v2 mockups; do not maintain duplicate component implementations. A dedicated **private 0.1.4 review** is now served at [the Quest review entry](https://www.aerobeat-workouts.com/review/release/0.1.4/integration.html), also linked from the review directory. This is a staged human-review candidate, not a GitHub Release, latest/stable promotion or whole-product acceptance. Shared-kit onboarding, Home, Search, Preview, gameplay and utilities are integrated; each screen still needs its own real behavior and visual approval.

Onboarding changes are later-release work: remove Sign In from the Webcam/VR choice and offer it from the main menu after calibration, using the approved mockup. They do not change build40. Home v2 design direction is approved; **Derrick must approve each real in-engine screen before golden locking or release acceptance**. Mockup checks alone are not game proof.

**Current served private artifact is RC1: `integration-BXyB3ftc.js`.** Fresh HTTP checks confirm the entry and directory alias; metadata returns 403. It was published for UI feedback, not gameplay acceptance. Its recorded December 11 check failed the first Daily Flow song, Primo Victoria, at client PCM validation before playback; the other three were not attempted on RC1. Stable/latest/immutable releases and skipped build40 are unchanged. Download success and prior-build passes do not make this candidate playable.

**The automatic latest pipelines are different artifacts.** The pipeline combines current menu-integration + UI for latest-game, and menu-layouts + UI for latest-ui, in disposable build clones. Lead467 records December 13 Latest run `142021-game` at **287 reported checks / 0 failures**, game `cb6bb9d5` + UI `2576c0f9`, before driver correction `2c131647`. Earlier failing December 12 results are superseded for those journeys, not relabeled. Native drivers now inspect shared Preview, Pause and Results; the host binds nested playlist Report to existing website forms. The mock owner separately records a focused public emulated Quest 3 run at **78/0**, mock `558e33db` / UI `9cd56d50`. These are different scopes, not one frozen release pass. Automated webcam T-pose steps use an approved reused still, not fresh human motion. Moving review pages do not replace RC1, stable or the frozen Home WIP.

**Historical older-review results, not current-candidate recertification:** returning VR Preview passed **93/93** with advancing audio and no MediaPipe requests; Mirror/Speed passed **247/247**. A stronger Mixed check passed **51/51**, rendering source-bound Flow → Boxing → Flow with at least 30 song-seconds of actual Boxing. No Boxing-hit, full-daily or physical acceptance follows. The knee check's 67/67 native assertions proved spawned drops and a hit/miss, but **Derrick rejected its visuals**: cues popped in rather than approaching along the lane. Required repair is ordinary lane travel, hollow inner top-row PREP rings and bottom-row 12-point STRIKE starbursts tilted toward the athlete, arriving together at authored hit time in both modes. Native success does not override that visual FAIL.

**Newer candidates are not the served build.** RC2 was separately staged and rejected after real Quest setup/input failures and a reproducible first-song audio-clock failure; do not promote it. A later diagnostic completes the first song, then meets a second-song server-generation error. That diagnostic's byte observer failed, so it is not fresh original-byte proof. RC4 has a relayed human Quest 3 single-click/calibration pass and reviewed recording, not natural all-four-song, complete audio or golden acceptance. The latest consolidated source still needs its own actual-artifact review.

**Browser-local calibration is now host-bound, with build-specific proof.** Root `6e527fcc` implements separate VR/webcam saved measurements, saved skip after real entry, current-mode Recalibrate/Back and refresh-only mode switching; no account metrics are read or saved. Completed measurement survives lowered arms, aborted reholds and transient tracking loss without inventing live readiness. Webcam measurement is enabled only on calibration; framing and T-pose Pause remain live. The separate mock's actual native XR journey passes **26/26**, including saved return, per-mode isolation, canceled mode choice and owner-correct Back. That mock result is not real-game or physical Quest acceptance. The earlier real-game capture was **16/17**: measured calibration and native Continue → Home succeeded, but the requested brief-input stimulus exceeded its 40–80 ms bound. This does not establish a product dwell regression; remaining controller/webcam coverage is open. See the current [input policy](vr-and-webcam-input.md).

**Performance remains unaccepted.** R16's sorting change was dropped: it did not improve elapsed preparation on both Quests and graph delivery slowed. Retained R15's narrow transport gain and all earlier R10 timings are historical, not measurements of RC1 or the latest source. No new startup/frame-budget pass follows from UI, audio or calibration repairs.

**Home and Preview have advanced beyond RC1.** The mock now exercises one nine-card carousel with native arrows across category boundaries and disabled endpoints. Its focused public XR run reaches Home through native calibration, selects the snapped card, and checks Preview arrows, drag and right-stick input. Hidden and partly revealed Seated input leaves the preference unchanged; fully visible input toggles and restores it. This does not settle rapid reversal, multi-item More, modal behavior, mask pixels or broader scrolling/fidelity gates. The separately published Home WIP remains frozen. Real-game Home still supplies daily, recommended and library data with unknown completion; the mock's nine supplied playlists do not establish the approved Recommended / Popular / New to you game content. UI92 also records a displaced webcam Home selection. Root remains responsible for real data and navigation, not the SDK inventing them.

**The gameplay HUD choice is not approved.** Two independent reviewers recommend the unified B layout from the original Silver Screen webcam/VR comparisons because Score clears the center cue path and the multiplier is visible. They still found notes crossing song details, a B note over Pause, and faint/small VR secondary text. The captures are unsynchronized and zero-score; they do not validate populated values or headset readability. UI `9cd56d5` keeps Pause stationary when the first score arrives; `e7c562a` enlarges VR Combo/Multiplier and `2576c0f` adjusts webcam placement for its field of view. The private `.hud467-dec13` build uses game `f6f29637` with a locally changed UI pin, not a release. Revised populated captures, moving-note clearance, both Pause dwells and the Aqua Flow90 cue still need review. Derrick's layout choice remains open.

**Real Preview and Pause now have bounded local evidence.** A reviewed original-provider Preview movie shows Play, advancing stream time, Stop and Close on Root `e476fa84` / UI `8a8b502`; it does not prove physical audibility or every cleanup path. Missing provider previews stay hoverable but selection-disabled, with an optional reason supported by the host (`16633523`, UI `c5dbdea`). Nine disabled-audio clauses pass in the mock, while three separate text-fit failures remain. That mock used the fallback “Preview” hover; a supplied reason was not exercised. A later recorded-webcam/mouse guest movie proves Flow/Easy, audio-clock suspension during Pause, Resume and manual Exit → Results → Home. It is partial play, not natural completion, gesture, VR, Boxing or physical acceptance. The paid natural-playlist capture was interrupted for migration and must not be counted as passed.

**Remaining acceptance:** green Latest journeys do not complete natural Daily all four songs plus the cached regression, high-energy gameplay performance, latest-spec controller/webcam behavior or final visuals. Lead467's corrected local Flow90 packages advance naturally through two songs into the third in IWER; that is not live-package, fourth-song or 1.25× proof. Eight Mixed packages pass timing checks, not visible-warning or full playback acceptance. New webcam HUD recapture stopped at measured calibration before gameplay; its cause is unresolved. User reports of early playlist completion, grey song options and cold preparation failures are not cleared by source fixes. Prior rejected knee visuals remain unaccepted pending current-artifact review; ghost art/motion review is separate from full gameplay acceptance. Nothing here authorizes stable promotion or a whole-product pass.

## Design truth and approval limits

Round5 source **`810b438a658032a76ecb5c4f4aae176bb31f3aec`**, design bundle `index-CCDNW_zl.js`, registration `c93d58d`, is the consumed reference. Registration specifies **structural** fidelity, provisional approval maturity, flat 1600×1000 and IWER 1280×800. The corrected paid Preview now has the registered Canvas/geometry/token and screenshot/diff/metric set; remaining anchors still need their own evidence. Design-review passes are not production passes; source tests are not visual acceptance. The Options reference recipe was corrected to **Fixed3** on December 3 without changing design bytes; genuine paid functional coverage still requires Fixed1–5.

The owning integration plan retains all three golden families and nine anchors. Candidate screenshots and partial comparisons are not human-approved goldens or whole-menu completion.

## Safe Harbor transition is separate

Derrick adopted the product direction on December 3. Stop new company curation, keep existing scheduled dailies serving and leave the proposed shared song store inactive. December 5's shared-kit/Home v2 approval advances the UI design; it does not itself deploy the separate entitlement/discovery transition.

A replacement discovery Home (Popular / For You / Newest / Top Rated), public-library changes and revised Free/Pro access are proposed for a separately agreed transition. **Boxing moves to Pro only in the same release as that Home.** Current stable Boxing/theme entitlements are not changed by this document. The shared-kit plan now registers the approved Home v2 design direction, but real-screen approval, public discovery/quotas and the coupled entitlement rollout remain separate delivery gates. Do not treat that plan as proof the entire transition is implemented or as a legal guarantee. Existing Round5 references remain binding for unchanged screens.

## Sources

- Coordinator confirmation December 7 at 15:43 ET: Derrick skipped 0.1.3 December 5 at 22:53 ET after physical Quest FAIL; build40 never promoted. This supersedes menu-integration `.plans/2026-12-02-round5-real-menu.md` and its earlier Quest-only decision `4e96d57f`, plus `.plans/2026-12-05-013-quest-check.md` and `.plans/2026-12-05-common-ui-kit-014.md`, private boot-fix source `eb72730c` / delivery `d030a5ab`. Corrected35 comparison remains historical at `.ui-fidelity/evidence/round5-9d78-preview/corrected35/README.md`.
- Menu-integration `.plans/2026-12-11-shared-screens-release-candidate.md`, December 13 checkpoints through 2:37 PM ET (`2c131647`): attributed Latest run, private HUD captures, local Flow90 progress and outstanding gates. Shared native driver `scripts/e2e-integration.mjs` (`acc5274c`, `98b6b9f2`, `2c131647`); nested Report binding `21441ab2`.
- Menu-layouts `.plans/2026-12-11-home-preview-revision.md` (`1cf40dcc`), public focused XR driver `558e33db`: nine-card mock navigation and explicit remaining input/fidelity gaps. UI `.plans/2026-12-08-shared-menu-screens.md` (`b6d882a`, 3:39 PM ET): both reviewer recommendations and outstanding recapture/decision; HUD source `9cd56d5`, `e7c562a`, `2576c0f`.
- Private `.hud467-dec13` at `f6f29637`, locally modified `scripts/release-fingerprint.js` pinning UI `2576c0f9`: private diagnostic identity, not published release authority. Earlier R15/R16 measurements remain historical.
- Latest-pipeline `20567f36`, `.plans/2026-12-11-latest-pipeline.md` and `scripts/latest/README.md`; actual public latest-game/latest-ui metadata and status checked December 12 around 15:41 ET. Historical December 12 results were game 68/3 and UI 206/12; the December 13 owner results above supersede those game journeys and add separately scoped UI coverage. Reused-still/IWER evidence is not physical or release acceptance.
- Prior December 9 boundaries: `.plans/2026-12-08-daily-quest-p0.md`, `.plans/2026-12-09-webcam-menu-pointer.md` (`68767ece`), `.plans/2026-12-09-webcam-playability-binding.md` (`a5b703db`), `.plans/2026-12-09-vr-hit-haptics.md` (`c6d0d570`); seekable proof delivery `947ae810`.
- Prior menu-integration P0 records: `.plans/2026-12-07-workout-entitlements-p0.md` (`aed0f43a` / `8319f8ff`) and `.plans/2026-12-07-daily-playlist-p0.md` (`e69448cd` / `931146c3`), exact private installed checks and explicit remaining scope.
- Menu-layouts `.plans/2026-12-01-menu-design.md`, registered source `810b438` / docs `c93d58d` as consumed by integration.
- Release-tooling `.plans/2026-12-02-release-0.1.2.md`, completed stable acceptance and explicit load exception.
- Assembly `.plans/2026-12-03-safe-harbor-execution.md`, December 3 12:22 ET: adopted direction, pending execution approval.
- Actual GitHub Releases and public HTML/version checks, December 12 at 15:40 ET. Canonical assembly's dirty/diverged checkout was not switched or treated as current deployment authority.
