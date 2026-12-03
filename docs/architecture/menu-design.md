# Menu Design

This page separates the approved menu target, the released game and current development. Updated for the **December 3, 2026 daily pass**. The original December 1 design is no longer an accurate implementation inventory: the shared menu shipped in 0.1.0, stable is now 0.1.2, and Round5 production migration is in progress for 0.1.3.

Related: [Themes and theme kit](themes-and-theme-kit.md), [release process](../operations/release-process.md), [current status](status-2026-11.md), [playlists and curation](playlists-and-curation.md).

## Terms

- **Athlete:** a person playing; a guest has not signed in.
- **Free / paid:** current account tiers; the released paid offer is AeroBeat Premium. Pro is the label used in transition proposals, not a new identity system.
- **Personal theme:** the paid athlete's selected menu world. A playlist may bring its own theme.
- **Flat:** the ordinary browser view, normally with webcam input. **VR:** an immersive WebXR session.
- **Round5:** the approved menu design reference, not product version 5 or design revision 5. Its registered design revision is 1.

## What is released

Fresh public HTML/version checks on December 3 at 15:39 ET found **0.1.2**, frozen `7846600` / `integration-BPSfkvfe.js`, at root, latest and immutable 0.1.2. The release includes the shared 3D menu, two themes with paid selection, daily API playlists, Library, playlist runs, hosted flat/VR play, adaptive difficulty and sign-in. 0.1.2 adds uploaded/shared music, Friends setup/birthday/SMS consent, removed-song handling, theme gameplay colours and account-controlled diagnostics.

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

## Current 0.1.3 evidence, not installed acceptance

The integration plan's **December 3 15:37 checkpoint** identifies local-built `a232899e` / `integration-DyYTJXit.js`, product 0.1.3:

- Natural flat first between-song boundary passed **142/142**, including pause/resume and one-world return.
- Read-only Settings version/build line passed **33/33 flat** and **35/35 fresh IWER**, with retirement/remount and shared lifetime checks.
- Current acceptance is **2/26**, with **15/26 ever-proven**. Those counts are not interchangeable: old source/build evidence is not all current.
- Earlier black-frame failure is retained and not root-caused. Offline fidelity pairs remain partial/invalid where guest was used instead of signed-free. The 15:05 auth attempt stopped before app/auth load because fixture paths differed; source regression fixes are not new genuine-account proof.
- Real free/paid account, fixed levels, downgrade, remaining native flows, all registered fidelity anchors and exact-public-build owner checks remain outstanding. A queued VR source pickup needs combined build/testing; older consumer results do not certify it.

**No new 0.1.3 review tuple is published.** The actual public integration page returned HTTP 200 with older `integration-B1XsFaTu.js` (owner-recorded `3f2cd84`); its `version.json` returned 403. Neither public review nor current local source is stable root.

## Design truth and approval limits

Round5 source **`810b438a658032a76ecb5c4f4aae176bb31f3aec`**, design bundle `index-CCDNW_zl.js`, registration `c93d58d`, is the consumed reference. Registration specifies **structural** fidelity, provisional approval maturity, flat 1600×1000 and IWER 1280×800. Production still needs real Canvas/geometry/token observations and the registered screenshot/diff/metric set. Design-review passes are not production passes; source tests are not visual acceptance. The Options reference recipe was corrected to **Fixed3** on December 3 without changing design bytes; genuine paid functional coverage still requires Fixed1–5.

The owning integration plan retains all three golden families and nine anchors. Candidate screenshots and partial comparisons are not human-approved goldens or whole-menu completion.

## Safe Harbor transition is separate

Derrick adopted the product direction on December 3; **execution design still awaits approval**. Continue approved 0.1.3. Stop new company curation, keep existing scheduled dailies serving and leave the proposed shared song store inactive.

A replacement discovery Home (Popular / For You / Newest / Top Rated), public-library changes and revised Free/Pro access are proposed for a separately agreed transition. **Boxing moves to Pro only in the same release as that Home.** Current stable Boxing/theme entitlements are not changed by this document. Layout, public discovery contract, quotas, version/date and new Home reference still need approval; do not call it an already approved 0.1.4 feature or a legal guarantee. Existing Round5 references remain binding for unchanged screens.

## Sources

- Menu-integration `.plans/2026-12-02-round5-real-menu.md`, December 3 15:37 checkpoint, cutlines and fidelity registration.
- Menu-layouts `.plans/2026-12-01-menu-design.md`, registered source `810b438` / docs `c93d58d` as consumed by integration.
- Release-tooling `.plans/2026-12-02-release-0.1.2.md`, completed stable acceptance and explicit load exception.
- Assembly `.plans/2026-12-03-safe-harbor-execution.md`, December 3 12:22 ET: adopted direction, pending execution approval.
- Actual GitHub Releases and public HTML/version checks, December 3 at 15:38–15:39 ET. Canonical assembly's dirty/diverged checkout was not switched or treated as current deployment authority.
