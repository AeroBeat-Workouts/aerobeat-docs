# Menu Design

This page separates the approved menu target, the released game and current development. Updated for the **December 10, 2026 afternoon delta pass**. The original December 1 design is no longer an accurate implementation inventory: the shared menu shipped in 0.1.0, stable remains 0.1.2, 0.1.3 was skipped, and current review work is private 0.1.4.

Related: [Themes and theme kit](themes-and-theme-kit.md), [release process](../operations/release-process.md), [current status](status-2026-11.md), [playlists and curation](playlists-and-curation.md).

## Terms

- **Athlete:** a person playing; a guest has not signed in.
- **Free / paid:** current account tiers; the released paid offer is AeroBeat Premium. Pro is the label used in transition proposals, not a new identity system.
- **Personal theme:** the paid athlete's selected menu world. A playlist may bring its own theme.
- **Flat:** the ordinary browser view, normally with webcam input. **VR:** an immersive WebXR session.
- **Round5:** the approved menu design reference, not product version 5 or design revision 5. Its registered design revision is 1.

## What is released

Fresh public HTML/version checks on December 10 at 15:38 ET found **0.1.2**, frozen `7846600` / `integration-BPSfkvfe.js`, at root, latest and immutable 0.1.2. The release includes the shared 3D menu, two themes with paid selection, daily API playlists, Library, playlist runs, hosted flat/VR play, adaptive difficulty and sign-in. 0.1.2 adds uploaded/shared music, Friends setup/birthday/SMS consent, removed-song handling, theme gameplay colours and account-controlled diagnostics.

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

**Current served private artifact is now frozen R10: `integration-CJokgF5b.js`.** Derrick approved that measured build for today's workout; the sole publisher staged it only to private 0.1.4. Fresh HTTP checks confirm the entry and directory alias; metadata returns 403. The owner verified exact entry/main/Worker bytes. Stable/latest/immutable releases and skipped build40 are unchanged. Prior account, Aqua, boot and older-review results remain build-bound, not automatic acceptance on R10.

**Historical older-review results, not R10 recertification:** returning VR Preview passed **93/93** with advancing audio and no MediaPipe requests; Mirror/Speed passed **247/247**. A stronger Mixed check passed **51/51**, rendering source-bound Flow → Boxing → Flow with at least 30 song-seconds of actual Boxing. No Boxing-hit, full-daily or physical acceptance follows. The knee check's 67/67 native assertions proved spawned drops and a hit/miss, but **Derrick rejected its visuals**: cues popped in rather than approaching along the lane. Required repair is ordinary lane travel, hollow inner top-row PREP rings and bottom-row 12-point STRIKE starbursts tilted toward the athlete, arriving together at authored hit time in both modes. Native success does not override that visual FAIL.

**R10 source and measured behavior:** Source `80372e57`, Content `47d9e13` and Renderer `d8fbf2c` build `integration-CJokgF5b.js`. The normal server-final audio is validated and decoded once during Preview, overlapping complete song-family preparation and shader warmup; full validation still gates use. All 196 distinct affected source cases passed and the build succeeded; the configured console check skipped. Earlier webcam menu/Flow hand-composition and haptics changes are not evidence of acceptance on frozen public review bytes.

**Real-headset R10 clocks improve, but the budget still fails.** From ordinary press start to countdown, Quest 2 took **3.142 seconds (FAIL under 3 seconds)** and Quest 3 **2.540 seconds (PASS this case)**. From action consumption after the normal held-selection gesture, they took **2.598 / 1.984 seconds**; those shorter values are not literal press latency. The intentional three-second countdown is additional. Both headsets still exceeded the **50 ms frame limit**, including Preview, countdown and initial play. These are actual native Quest clocks with **scripted input**, not IWER, human-controller, audible/pixel-onset or published-product acceptance.

**Latest local candidate R15 is measured, not published.** Source `1db22b81` / SDK `c36e4d7` builds `integration-C1pUACR9.js`. Its bounded two-batch pipeline shortens graph delivery **29.5% on Quest 2 / 24.5% on Quest 3** versus R14 and is retained for that narrow gain. Literal press-to-countdown is nevertheless **17.667 / 4.034 seconds**; both fail startup and all 50 ms frame budgets. Quest 2 is dominated by slow acquisition and after-family decode; Quest 3 has less Preview lead and a longer post-Worker join whose cause is not exclusively established. One pair per build/device does not prove a general startup regression or speedup. Complete five-package validation, one incoming immutable audio decode, ordered publication and cache-after-playing remain intact. Focused checks/build pass; these real-headset scripted clocks are not IWER, human-controller or pixel/audible acceptance.

**Shared Preview supplier, not game delivery:** `5f595de` centers Pro crowns and unifies smooth scrolling; Preview35 `4805a57` (checkpoint `8565747`) adds richer headers and center song/details views while retaining native Settings/Modifiers. Library checks and the first normal-host build/source checks pass, but intake found the supplied unavailable/skipped count was not painted; its correction is in progress. Actual-host interaction, captures/fidelity and audio acceptance remain open. Game integration keeps this UI intake held, so neither served R10 nor measured R15 claims these changes.

**Remaining acceptance:** the older-review knee visual rejection remains unresolved; source/build changes and indexed proof-movie delivery do not erase that verdict. Webcam live behavior, height/contact, other-world visibility, complete text/goldens and broader physical gameplay approval remain open. R15's measured transport gain does not transfer to served R10 or establish release readiness. Further optimization needs the next bounded owner decision, not an automatic rollout; all broader requirements remain.

## Design truth and approval limits

Round5 source **`810b438a658032a76ecb5c4f4aae176bb31f3aec`**, design bundle `index-CCDNW_zl.js`, registration `c93d58d`, is the consumed reference. Registration specifies **structural** fidelity, provisional approval maturity, flat 1600×1000 and IWER 1280×800. The corrected paid Preview now has the registered Canvas/geometry/token and screenshot/diff/metric set; remaining anchors still need their own evidence. Design-review passes are not production passes; source tests are not visual acceptance. The Options reference recipe was corrected to **Fixed3** on December 3 without changing design bytes; genuine paid functional coverage still requires Fixed1–5.

The owning integration plan retains all three golden families and nine anchors. Candidate screenshots and partial comparisons are not human-approved goldens or whole-menu completion.

## Safe Harbor transition is separate

Derrick adopted the product direction on December 3. Stop new company curation, keep existing scheduled dailies serving and leave the proposed shared song store inactive. December 5's shared-kit/Home v2 approval advances the UI design; it does not itself deploy the separate entitlement/discovery transition.

A replacement discovery Home (Popular / For You / Newest / Top Rated), public-library changes and revised Free/Pro access are proposed for a separately agreed transition. **Boxing moves to Pro only in the same release as that Home.** Current stable Boxing/theme entitlements are not changed by this document. The shared-kit plan now registers the approved Home v2 design direction, but real-screen approval, public discovery/quotas and the coupled entitlement rollout remain separate delivery gates. Do not treat that plan as proof the entire transition is implemented or as a legal guarantee. Existing Round5 references remain binding for unchanged screens.

## Sources

- Coordinator confirmation December 7 at 15:43 ET: Derrick skipped 0.1.3 December 5 at 22:53 ET after physical Quest FAIL; build40 never promoted. This supersedes menu-integration `.plans/2026-12-02-round5-real-menu.md` and its earlier Quest-only decision `4e96d57f`, plus `.plans/2026-12-05-013-quest-check.md` and `.plans/2026-12-05-common-ui-kit-014.md`, private boot-fix source `eb72730c` / delivery `d030a5ab`. Corrected35 comparison remains historical at `.ui-fidelity/evidence/round5-9d78-preview/corrected35/README.md`.
- Current December 10 performance: `.plans/2026-12-08-daily-quest-p0.md`, frozen served R10 `80372e57`; local R15 `1db22b81` / SDK `c36e4d7` and `.plans/evidence/2026-12-10-r15-sdk-paired-diagnosis.md`. The 15:35 paired KEEP decision is a transport improvement, not startup/frame or release acceptance.
- Prior December 9 boundaries: `.plans/2026-12-08-daily-quest-p0.md`, `.plans/2026-12-09-webcam-menu-pointer.md` (`68767ece`), `.plans/2026-12-09-webcam-playability-binding.md` (`a5b703db`), `.plans/2026-12-09-vr-hit-haptics.md` (`c6d0d570`); seekable proof delivery `947ae810`.
- Prior menu-integration P0 records: `.plans/2026-12-07-workout-entitlements-p0.md` (`aed0f43a` / `8319f8ff`) and `.plans/2026-12-07-daily-playlist-p0.md` (`e69448cd` / `931146c3`), exact private installed checks and explicit remaining scope.
- Menu-layouts `.plans/2026-12-01-menu-design.md`, registered source `810b438` / docs `c93d58d` as consumed by integration.
- Release-tooling `.plans/2026-12-02-release-0.1.2.md`, completed stable acceptance and explicit load exception.
- Assembly `.plans/2026-12-03-safe-harbor-execution.md`, December 3 12:22 ET: adopted direction, pending execution approval.
- Actual GitHub Releases and public HTML/version checks, December 10 at 15:38 ET. Canonical assembly's dirty/diverged checkout was not switched or treated as current deployment authority.
