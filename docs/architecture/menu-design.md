# Menu Design

This page separates the approved menu target, the released game and current development. Updated for the **December 4, 2026 daily pass**. The original December 1 design is no longer an accurate implementation inventory: the shared menu shipped in 0.1.0, stable is now 0.1.2, and Round5 production migration is in progress for 0.1.3.

Related: [Themes and theme kit](themes-and-theme-kit.md), [release process](../operations/release-process.md), [current status](status-2026-11.md), [playlists and curation](playlists-and-curation.md).

## Terms

- **Athlete:** a person playing; a guest has not signed in.
- **Free / paid:** current account tiers; the released paid offer is AeroBeat Premium. Pro is the label used in transition proposals, not a new identity system.
- **Personal theme:** the paid athlete's selected menu world. A playlist may bring its own theme.
- **Flat:** the ordinary browser view, normally with webcam input. **VR:** an immersive WebXR session.
- **Round5:** the approved menu design reference, not product version 5 or design revision 5. Its registered design revision is 1.

## What is released

Fresh public HTML/version checks on December 4 at 15:38 ET found **0.1.2**, frozen `7846600` / `integration-BPSfkvfe.js`, at root, latest and immutable 0.1.2. The release includes the shared 3D menu, two themes with paid selection, daily API playlists, Library, playlist runs, hosted flat/VR play, adaptive difficulty and sign-in. 0.1.2 adds uploaded/shared music, Friends setup/birthday/SMS consent, removed-song handling, theme gameplay colours and account-controlled diagnostics.

Keep release-specific limits visible: friend privacy sharing controls are not in 0.1.2; email/SMS sending stays disabled; the developer panel's published VR display is unverified. Playlist-theme memory remains per playlist rather than the original per-athlete target. Do not apply later source changes to kept releases.

The Release Lead records final root 163 functional passes and eight comparisons, plus genuine sign-in 8/8 across root and immutable. Startup load still failed its original reference and was separately accepted by Derrick. These are owner-attributed browser results, not a new docs acceptance run or physical Quest proof.

## Approved design rules

1. **One world:** menu, gameplay and results share one theme world in flat and VR. A screen change does not create a new app, camera or XR session. Only a VR theme swap fades to black; the prototype's flat crossfade is not a production requirement.
2. **Shared gameplay shapes:** themes can set colours, not redefine notes, arrows or equipment.
3. **Paid affordances:** show locked features clearly, with the approved Premium-selection prompt. A lock does not replace authoritative service entitlement checks.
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

The integration owner's December 4 checkpoint identifies corrected **build35**, assembly `972a9803+` / `integration-DzzWdjnM.js`, with the same 18 approved supplier pins:

- **Paid Preview: bounded local acceptance.** Real flat 52/52 and IWER 76/76 passed, including native identity, paid fixed choice/free-switch locking and no unintended gameplay. The comparison owner supplied both actual screenshots, original-reference composites, token tables, geometry, metrics and residual lists; the parent reviewed them and closed the repair/comparison tasks. Required progress labels, separator, original current-theme art/name and Issue/header clearance now match.
- **Structural, not pixel-exact.** Both valid comparisons received GO WITH FOLLOW-UPS at the unchanged structural tier. Strict raw differences were 12.69% flat and 23.04% IWER; these are advisory here, not a claimed 5% full-frame match. Unknown rendering fields, changing reveal/material phase and lower IWER projection remain explicit limits. No new reference or tolerance was invented.
- **Exact internal publication, not a release.** The sole publisher served frozen35 without rebuild at [the generated integration entry](https://www.aerobeat-workouts.com/review/integration/integration.html). Docs HTTP checks on December 4 at 15:38 ET confirm its Dzz bundle. The directory/default index still serves older B1XsFaTu and `version.json` returns 403. Legacy HTML proof metadata is not the Settings version. Root/latest stay 0.1.2; this target is not a new Derrick review.
- **Genuine recording: calibration boundary only.** The owner reports that the original body recording qualified for unchanged native calibration. The wrapper still exited 1 on a separate telemetry-attempt assertion; this is not an overall pass. C40 staged the complete converted input and started a browser, but stopped before any driver/context/journey at its deadline. The full flat case remains unrun at the 15:02 checkpoint.
- **Next:** run the existing full flat journey with genuine input, complete the served guest IWER and domain-owner checks, then finish remaining account, fixed-level and all-nine-anchor coverage. The guest served check was still operationally pending in its 15:24 owner checkpoint; setup aborts and a running attempt are not product results. Earlier source/local proofs do not certify this served tuple.

A separate [webcam-capture utility](https://www.aerobeat-workouts.com/review/webcam-capture/) was published for original local WebM recording, with no audio or upload. Its owner verified real served Record→Stop→Download using a recorded fake camera and viewed the screenshots. This proves the utility's download flow, not physical-camera or full-game acceptance. It adds a separate required utility row; partial Preview evidence does not complete the original menu matrix.

## Design truth and approval limits

Round5 source **`810b438a658032a76ecb5c4f4aae176bb31f3aec`**, design bundle `index-CCDNW_zl.js`, registration `c93d58d`, is the consumed reference. Registration specifies **structural** fidelity, provisional approval maturity, flat 1600×1000 and IWER 1280×800. The corrected paid Preview now has the registered Canvas/geometry/token and screenshot/diff/metric set; remaining anchors still need their own evidence. Design-review passes are not production passes; source tests are not visual acceptance. The Options reference recipe was corrected to **Fixed3** on December 3 without changing design bytes; genuine paid functional coverage still requires Fixed1–5.

The owning integration plan retains all three golden families and nine anchors. Candidate screenshots and partial comparisons are not human-approved goldens or whole-menu completion.

## Safe Harbor transition is separate

Derrick adopted the product direction on December 3; **execution design still awaits approval**. Continue approved 0.1.3. Stop new company curation, keep existing scheduled dailies serving and leave the proposed shared song store inactive.

A replacement discovery Home (Popular / For You / Newest / Top Rated), public-library changes and revised Free/Pro access are proposed for a separately agreed transition. **Boxing moves to Pro only in the same release as that Home.** Current stable Boxing/theme entitlements are not changed by this document. Layout, public discovery contract, quotas, version/date and new Home reference still need approval; do not call it an already approved 0.1.4 feature or a legal guarantee. Existing Round5 references remain binding for unchanged screens.

## Sources

- Menu-integration `.plans/2026-12-02-round5-real-menu.md`, December 4 checkpoint, cutlines, fidelity registration and `.ui-fidelity/evidence/round5-9d78-preview/corrected35/README.md`.
- Menu-layouts `.plans/2026-12-01-menu-design.md`, registered source `810b438` / docs `c93d58d` as consumed by integration.
- Release-tooling `.plans/2026-12-02-release-0.1.2.md`, completed stable acceptance and explicit load exception.
- Assembly `.plans/2026-12-03-safe-harbor-execution.md`, December 3 12:22 ET: adopted direction, pending execution approval.
- Actual GitHub Releases and public HTML/version checks, December 4 at 15:38 ET. Canonical assembly's dirty/diverged checkout was not switched or treated as current deployment authority.
