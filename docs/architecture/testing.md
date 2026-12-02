# Testing Strategy

AeroBeat tests what an athlete would actually hit. A real browser runs the real build. Real Beat Saber maps go through the real converter. The service runs on real or emulated AWS stores. A green unit test is not enough to call something done.

Facts on this page are as of 2026-12-02. The rules for what counts as proof are in the [Verification Standard](../operations/verification-standard.md); this page is the map of test levels and commands.

The Godot-era strategy (GUT, `.testbed/` projects, CI coverage gates) is retired. It is kept in the [archive](../archive/godot-era/architecture/testing.md).

## The verification standard in short

Derrick set these rules on 2026-11-30. Every Task Lead slice follows them.

- **E2E tests of real journeys.** Every change a person can see ships an automated end-to-end (E2E) test. It drives the real build the way a person does (clicks, taps, an emulated headset or a fake camera) and checks the visible outcome. "The page loads with no console errors" does not count.
- **Run against the deployed target** when one exists, with real network calls (BeatSaver, the AeroBeat API). For review pages that is the public `https://www.aerobeat-workouts.com/review/...` URL.
- **Goldens at 5%.** Visual states are compared pixel by pixel with an approved screenshot (a **golden**). A state fails when more than 5% of compared pixels differ, unless a tighter tolerance is set.
- **Derrick accepts goldens.** A captured screenshot stays a **candidate** until Derrick approves it. As of 2026-12-01 every golden set is still a candidate.

Full rules, golden folders and what counts as evidence: [Verification Standard](../operations/verification-standard.md).

## Levels

| Level | What it checks | Tools |
| :--- | :--- | :--- |
| **Static checks** | JSDoc types with no `any`, public-import boundaries, web component rules, no stray console output. | `npm run check` in every web package |
| **Unit** | Pure logic: conversion rules, scoring, calibration math, admission rules, XR input mapping. | `node` test scripts; no framework |
| **Browser** | Real Chromium through Playwright: rendering pixels, IndexedDB, Workers, iframe embedding, camera fixtures. | `npm run test:browser` |
| **Signed build** | The exact build that would ship, played through its own controls. | `aerobeat-web-assembly` scripts such as `test:movement-replay` and `test:bomb-core` |
| **E2E journeys and goldens** | Whole user journeys on the built or deployed page: menu, flat Play and Test, touch, emulated VR, fake webcam, API playlists. Screenshots diffed against goldens. | The suites listed below |
| **Service end to end** | Real maps through real intake and conversion; the service API on real pipeline code and AWS stores. | `aerobeat-e2e-testing`, live scripts in `aerobeat-vendor-aws/ops/` |
| **Human playtest** | A person playing on a phone, a PC with a real camera, or a Quest headset. | Derrick's playtests; the release human gate |

## Web packages

Each `aerobeat-web-*` repo follows the same commands:

```bash
npm run check         # static rules
npm test              # check + unit
npm run test:browser  # real Chromium, where the package needs a browser
```

Test data lives in `fixtures/`. Recorded movement and synthetic pose replays let gameplay and input tests run without a camera. Synthetic fixtures prove code paths. They do not replace a physical camera test.

## The game build

`aerobeat-web-assembly` runs the widest suite:

- `npm test`: static checks plus about fifty validators for wiring, settings, assets and release rules.
- `npm run test:browser`: pixel checks, cross-origin iframe checks, phone-sized layouts and performance probes.
- After a clean signed build: focused checks for the current release, for example `npm run test:bomb-core` or `npm run test:disk-recording`.

These older checks use fixture cameras and poses. They do not compare goldens and do not prove how play feels on a real phone or headset.

## E2E suites

These drive real journeys and write golden diffs. Run them one after another; the agent machine runs one browser at a time. The full table, with default targets, is in [Verification Standard: The E2E suites that exist](../operations/verification-standard.md#the-e2e-suites-that-exist).

| Suite | Command | Covers |
| :--- | :--- | :--- |
| Menu integration (branch `menu-integration`) | `npm run test:e2e-integration` | Home, flat Play and Test, touch, settings and themes, library, VR on an emulated Quest 3, fake webcam, goldens |
| Integration with the API (branch `menu-integration`) | `npm run test:e2e-integration-api` | Daily playlist from the real API, fallback, guest refusal |
| VR review pages | `node scripts/e2e-vr-visual-test.mjs` | BeatSaver search and import, Test and Play in VR, tracked hands, Boxing punches, menu-to-song handoff |
| Theme review site | `node design/theme-demo/review-e2e.mjs` | Flat and VR menus, theme picker, fake webcam |
| Playlist review | `node scripts/e2e-playlist-review.mjs --playlist=<id>` | Every song of a playlist, full length, in Flow and Boxing. Each chart is forced with the test hook below |

**Forcing a chart in tests.** The game no longer has a Difficulty select: it picks the chart from the athlete's rating. Automated runs that need an exact chart set the test-only property `forcedDifficultyPackageId` on the `<aero-game>` element to a library package ID. Play then uses that chart with adaptive difficulty off. No menu control sets it, so athletes never see it. It is on `aerobeat-web-assembly` `main` since 2026-12-01 (`70f8db9`); the VR review E2E covers it with `--journey=forced`. A second hook that forces a chart by name (`?chart=Hard` or `setChartOverride()`) was committed on a local branch but is not on GitHub or `main` as of 2026-12-02.

**Emulated VR** uses IWER (Meta's Immersive Web Emulation Runtime), which fakes a Quest 3 headset, controllers and hands in Chromium. **Fake webcam** journeys give Chromium a fake camera instead of a real one. Both prove the journey works; neither replaces Derrick's headset or a real camera. See [VR and Webcam Input](vr-and-webcam-input.md#testing).

## Release gates

From release 0.1.0, a build passes these gates in order. Derrick approved them on 2026-12-01. The tooling that runs steps 1–4 and the release itself is built (`scripts/release/gates.mjs` and `publish.sh` in `aerobeat-web-assembly`). As of 2026-12-02 the 0.1.0 candidate has not yet passed them.

1. Source tests in each repo.
2. Candidate build, repo gates and the release fingerprint check.
3. Local E2E journeys and golden diffs against the candidate.
4. Staging publish under `/review/`, then the same E2E against the public URL with the real API.
5. Human gate: Derrick plays staging on Quest and desktop and approves key screenshots.
6. Release to `/review/latest/`, `/releases/<version>/` and a GitHub Release, then E2E against `/review/latest/`.
7. Separately, and only when Derrick and the Coordinator decide: promote a release to the site root (stable), then E2E against the live URL.

Every feature or fix brings one or more E2E tests. Performance checks are gates too (see [Performance](performance.md)). Details: [Release Process](../operations/release-process.md#gates-in-order).

## Server

```bash
cd aerobeat-bsgen-service && npm run check   # seam guard + unit tests, no network or GPU
cd aerobeat-vendor-aws && npm test            # seam contract against S3/DynamoDB emulators
cd aerobeat-e2e-testing && npm test           # real BeatSaver archives through real intake/conversion
```

- **Seam contract:** the local stores in `aerobeat-bsgen-service/src/local/` define the contract. Each vendor implementation must pass the same tests.
- **Seam guard:** `check-seams.js` fails if any service source file imports a vendor SDK.
- **Acceptance gate:** generated packages must pass `inspectBeatSaverArchive` and the real converter. A JSON shape check once passed an archive that intake then rejected, so shape checks are not accepted as proof.
- **Fixtures are fetched, not committed:** BeatSaver archives contain third-party audio, so tests download them by map id into a git-ignored cache.
- **Live API checks:** after a deploy, scripts in `aerobeat-vendor-aws/ops/` exercise the deployed API, for example `e2e-playlists.sh`, `e2e-curation.sh`, `e2e-roles.sh` and `e2e-rating-capture.sh`. A post-deploy guard checks that every song in an approved or scheduled playlist still serves.

## Accounts

- `aerobeat-web-api`: `npm test` with fakes, and `npm run test:browser` against the real hosted sign-in page and the live API with a throwaway athlete.
- After each deploy, live checks cover the free allowance, admin tier changes, signed Stripe events and refusal of forged events.

## Not covered yet

As of 2026-12-02:

- Load and concurrency tests of the deployed API, and queue behaviour across tiers under load.
- Real-headset and real-phone proof is still by hand (Derrick's playtests).
