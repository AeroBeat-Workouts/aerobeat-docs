# Menu Design

This page separates the approved menu target, the released game and current development. Updated for the **December 6, 2026 daily pass**. The original December 1 design is no longer an accurate implementation inventory: the shared menu shipped in 0.1.0, stable is now 0.1.2, and Round5 production migration is in progress for 0.1.3.

Related: [Themes and theme kit](themes-and-theme-kit.md), [release process](../operations/release-process.md), [current status](status-2026-11.md), [playlists and curation](playlists-and-curation.md).

## Terms

- **Athlete:** a person playing; a guest has not signed in.
- **Free / paid:** current account tiers; the released paid offer is AeroBeat Premium. Pro is the label used in transition proposals, not a new identity system.
- **Personal theme:** the paid athlete's selected menu world. A playlist may bring its own theme.
- **Flat:** the ordinary browser view, normally with webcam input. **VR:** an immersive WebXR session.
- **Round5:** the approved menu design reference, not product version 5 or design revision 5. Its registered design revision is 1.

## What is released

Fresh public HTML/version checks on December 6 at 15:36 ET found **0.1.2**, frozen `7846600` / `integration-BPSfkvfe.js`, at root, latest and immutable 0.1.2. The release includes the shared 3D menu, two themes with paid selection, daily API playlists, Library, playlist runs, hosted flat/VR play, adaptive difficulty and sign-in. 0.1.2 adds uploaded/shared music, Friends setup/birthday/SMS consent, removed-song handling, theme gameplay colours and account-controlled diagnostics.

Keep release-specific limits visible: friend privacy sharing controls are not in 0.1.2; email/SMS sending stays disabled; the developer panel's published VR display is unverified. Playlist-theme memory remains per playlist rather than the original per-athlete target. Do not apply later source changes to kept releases.

The Release Lead records final root 163 functional passes and eight comparisons, plus genuine sign-in 8/8 across root and immutable. Startup load still failed its original reference and was separately accepted by Derrick. These are owner-attributed browser results, not a new docs acceptance run or physical Quest proof.

## Approved design rules

1. **One world:** menu, gameplay and results share one theme world in flat and VR. A screen change does not create a new app, camera or XR session. Only a VR theme swap fades to black; the prototype's flat crossfade is not a production requirement.
2. **Shared gameplay shapes:** themes can set colours, not redefine notes, arrows or equipment.
3. **Paid affordances:** show locked features clearly; only deliberate selection opens Premium, not passive hover/dwell. A lock does not replace authoritative service entitlement checks.
4. **Visible system controls:** fullscreen/Exit VR, Settings and Account remain accessible. No hidden developer tool or mock payment is an athlete feature.
5. **Explicit Play:** selecting a card opens its preview; it never starts the song automatically.

## Screen target and migration

The approved Round5 design, rather than the older December 1 prose alone, governs current layout and interaction. The first production slice is partial: it is not the entire menu redesign.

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

## Current 0.1.3 evidence, not release acceptance

The integration owner's December 5 checkpoint identifies frozen **build40**, assembly `faa0ffda` / `integration-BFXara0H.js`. The publication owner checked all 86 files and protected paths; the integration parent accepted publication. Fresh docs HTTP checks confirm BFX at [the exact generated entry](https://www.aerobeat-workouts.com/review/integration/integration.html). The directory/default index still serves older B1XsFaTu and version metadata returns 403. Root/latest remain 0.1.2.

- **Locked controls now require deliberate selection.** Resting a pointer or dwelling over a locked control no longer opens Premium. Deliberate mouse/touch/ray selection still does, and Upgrade remains available. Installed checks verified that guest access was not granted.
- **Run52: installed flat guest flow passed 142/142**, with zero page errors. It used the genuine recorded input and unchanged build40. Natural Between, once-only next-song advance, Pause/Resume, Exit to stopped Results and Back to Home passed in the same app/camera/theme/game world. The owner reviewed the Between/Results screenshots. This is recorded-input functional proof, not a new physical-camera, pixel-fidelity or headset pass.
- **Historical fidelity stays build-bound.** Corrected build35's paid Preview had 128/128 local functional checks and both original-reference comparisons accepted structurally with follow-ups. That is not a fresh build40 paid/IWER or all-nine-anchor pass. Candidate birthday images are also not approved goldens.
- **Revised release decision, December 5 at 18:35 ET (`4e96d57f`):** Derrick accepted unchanged build40 on the evidence that passed. Run57 guest-flat also passed **142/142**. Paid and IWER automated acceptance are **unproven, not passing**; the final attempt failed a guest Issue-category check and did not reach those cases. **Only Derrick's physical Quest check remains as the 0.1.3 gate.** After his PASS, the Coordinator authorizes the sole publisher to promote that exact build. No PASS or promotion is recorded at this docs check. Do not keep the superseded full-suite requirement alive, relabel failed attempts, or rebuild private 0.1.4 as 0.1.3.

A separate [webcam-capture utility](https://www.aerobeat-workouts.com/review/webcam-capture/) was published for original local WebM recording, with no audio or upload. Its owner verified real served Record→Stop→Download using a recorded fake camera and viewed the screenshots. This proves the utility's download flow, not physical-camera or full-game acceptance. It adds a separate required utility row; partial Preview evidence does not complete the original menu matrix.

## 0.1.4: common UI kit and private next runtime

Derrick assigned the **common UI kit release** on December 5. One `@aerobeat/web-ui/menu-kit` package serves real menus and Home v2 mockups; do not maintain duplicate component implementations. The private aggregate baseline **`a19cb5cf`** is pushed and verified, not publicly deployed. Shared-kit onboarding, Home, Search, Preview, gameplay and utilities are integrated; each screen still needs its own real behavior and visual approval.

Onboarding changes are later-release work: remove Sign In from the Webcam/VR choice and offer it from the main menu after calibration, using the approved mockup. They do not change build40. Home v2 design direction is approved; **Derrick must approve each real in-engine screen before golden locking or release acceptance**. Mockup checks alone are not game proof.

**Verified private guest Flow boundary:** actual14 completed genuine calibration, saved return without another T-pose, Search → selection → Preview → native Flow with advancing audio in the same world. Its 199 affected source checks and build passed. This is not broad Preview, paid/modifier, generator, VR, physical or golden acceptance.

**Pause/Results is the next boundary, not an all-green run.** Actual15 observed Pause holding native audio, Music/SFX saved/native lower-and-restore, and Resume advancing the same run. Its overall verdict remains FAIL because its final witness expected `stopped` where the pinned SDK correctly returns `completed`; Exit did stop audio and show Stopped Results. That screenshot exposed old Results rendering. The owner repaired it to use the common kit, passed 161 affected checks and built fresh16; its genuine journey is still next at the December 6 14:16 checkpoint. Source/build proof is not a runtime or golden pass.

Restart, enabled multi-song Next, genuine Pause Recalibrate, broader accounts/VR and Derrick-approved goldens remain unproven. Knees/Mixed/audio/accessibility remain private 0.1.4 scope. Neither the aggregate source commit nor these guest observations authorize public 0.1.4, certify all historical tracker rows, or replace the separate build40 Quest gate.

## Design truth and approval limits

Round5 source **`810b438a658032a76ecb5c4f4aae176bb31f3aec`**, design bundle `index-CCDNW_zl.js`, registration `c93d58d`, is the consumed reference. Registration specifies **structural** fidelity, provisional approval maturity, flat 1600×1000 and IWER 1280×800. The corrected paid Preview now has the registered Canvas/geometry/token and screenshot/diff/metric set; remaining anchors still need their own evidence. Design-review passes are not production passes; source tests are not visual acceptance. The Options reference recipe was corrected to **Fixed3** on December 3 without changing design bytes; genuine paid functional coverage still requires Fixed1–5.

The owning integration plan retains all three golden families and nine anchors. Candidate screenshots and partial comparisons are not human-approved goldens or whole-menu completion.

## Safe Harbor transition is separate

Derrick adopted the product direction on December 3. Stop new company curation, keep existing scheduled dailies serving and leave the proposed shared song store inactive. December 5's shared-kit/Home v2 approval advances the UI design; it does not itself deploy the separate entitlement/discovery transition.

A replacement discovery Home (Popular / For You / Newest / Top Rated), public-library changes and revised Free/Pro access are proposed for a separately agreed transition. **Boxing moves to Pro only in the same release as that Home.** Current stable Boxing/theme entitlements are not changed by this document. The shared-kit plan now registers the approved Home v2 design direction, but real-screen approval, public discovery/quotas and the coupled entitlement rollout remain separate delivery gates. Do not treat that plan as proof the entire transition is implemented or as a legal guarantee. Existing Round5 references remain binding for unchanged screens.

## Sources

- Menu-integration `.plans/2026-12-02-round5-real-menu.md`, revised Quest-only decision `4e96d57f`, plus `.plans/2026-12-05-013-quest-check.md` and `.plans/2026-12-05-common-ui-kit-014.md`. Corrected35 comparison remains historical at `.ui-fidelity/evidence/round5-9d78-preview/corrected35/README.md`.
- Menu-layouts `.plans/2026-12-01-menu-design.md`, registered source `810b438` / docs `c93d58d` as consumed by integration.
- Release-tooling `.plans/2026-12-02-release-0.1.2.md`, completed stable acceptance and explicit load exception.
- Assembly `.plans/2026-12-03-safe-harbor-execution.md`, December 3 12:22 ET: adopted direction, pending execution approval.
- Actual GitHub Releases and public HTML/version checks, December 6 at 15:36 ET. Canonical assembly's dirty/diverged checkout was not switched or treated as current deployment authority.
