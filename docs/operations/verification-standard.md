# Verification Standard

Every AeroBeat change that a person can see must be proven by an automated test that does what that person does, on the real build. Visual states must also be compared with approved screenshots. Derrick set this rule on 2026-11-30. It applies to every Task Lead slice. Facts on this page are as of 2026-12-02.

## Why this rule exists

Twice, a page reported as "verified" failed for Derrick on first use:

1. A review link worked only on the private Tailscale network, so his Quest headset could not open it.
2. The published VR Visual Test showed BeatSaver "Failed to fetch" when he searched for a song. The page's content security policy blocked BeatSaver.

Both times the checks only loaded the page. They never searched, imported or played. A page that loads is not a page that works.

## Terms used on this page

- **E2E test (end-to-end test):** an automated browser test that drives the page the way a person does: clicks, taps, an emulated headset or a fake camera. It checks the visible outcome, such as a score.
- **Journey:** one complete user task, for example "search BeatSaver, import a song, start Test, enter VR, hit a note, see the score".
- **Real build:** the built page that users get, not the unbuilt dev server source. When a deployed copy exists, the real build is that deployed URL.
- **Golden:** an approved reference screenshot of one visual state.
- **Candidate golden:** a captured screenshot waiting for Derrick's approval.
- **IWER:** Meta's Immersive Web Emulation Runtime. It emulates a Quest headset, controllers and hands in Chromium, so VR journeys can run without a headset.

## Rule 1: E2E tests of real user journeys

- Every slice that changes user-visible behaviour ships an automated E2E test. The test performs the real journey on the real build.
- Run it against the deployed target the human will use, when one exists. For review pages that is the public `https://www.aerobeat-workouts.com/review/...` URL, not a local server.
- "The page loads with no console errors" is **not** an E2E test.
- Network steps (BeatSaver, the AeroBeat API on AWS) run for real, not mocked, in the published-target run.
- The `[complete]` report names the test file, the command and its output. A slice without them is not complete.

From 2026-12-01 the release process adds: every feature or bug fix has one or more E2E tests on real AeroBeat. They run before the change reaches `main` and again in the release checks. See [Release Process](release-process.md).

## Rule 2: visual checks against accepted goldens

- Visual states are captured as screenshots and compared pixel by pixel with a golden. The default tolerance is **5%**: a state fails when more than 5% of compared pixels differ. A tighter tolerance may be set per state.
- A golden is **accepted** only when Derrick approves it. Until then it is a candidate.
- Goldens live in a goldens folder with a `manifest.json`. Each entry records state, viewport, build, date and status (`candidate` or `accepted`).
- Each report gives a diff metric and a diff image per state. A visual check without a diff against a golden or candidate is not evidence.
- When behaviour changes on purpose, update the golden, record the change, and mark it as a candidate for Derrick to approve again.

## How the Coordinator applies it

- Every Task Lead assignment includes this standard.
- `[complete]` reports without E2E output, and golden diffs for visual work, are rejected.
- Candidate goldens are batched for Derrick's approval.

## Where goldens are stored

There are three golden sets as of 2026-12-01. **All of them are still candidates.** Derrick has not accepted any yet.

| Set | Folder | Written by | States | Pixel rule |
| :--- | :--- | :--- | :--- | :--- |
| Menu integration | `aerobeat-web-assembly-menu-integration/design/integration-goldens/` (branch `menu-integration`) | `scripts/e2e-integration.mjs` | 8 | per state: 40 of 255 for strict menu states, 25 for loose game and VR states; fail above 5% |
| VR review pages | `aerobeat-web-assembly/design/vr-visual-test-goldens/` | `scripts/e2e-vr-visual-test.mjs` | 18 | channel off by more than 25 of 255; fail above 5% |
| Theme demos | `aerobeat-web-assembly/design/theme-demo/goldens/` | `design/theme-demo/review-e2e.mjs` | 8 | channel off by more than 40 of 255; fail above 5% |

The newer sets keep images in `candidates/` and `accepted/` subfolders. The test compares with the accepted image when one exists, else with the candidate. A missing golden is written as a new candidate. To accept one, Derrick approves it; then copy the image to `accepted/` and set its manifest `status` to `accepted`.

Manifest fields used by the integration and VR sets:

- `state`, `viewport`, `date`, `status`.
- `build`: the assembly commit. The integration set also lists every package's commit in `sources`.
- `compare`: `strict` compares full resolution. `loose` first averages both images down to 1/8 resolution, so moving notes blur out.
- `masks`: rectangles that are not compared, each with a reason (for example an FPS counter).
- `history`: intentional changes to a candidate, with the reason.

Diff images and metrics are written to git-ignored run folders: `.tmp/integration-e2e/<run>/`, `.tmp/vr-e2e/<run>/` and `design/theme-demo/goldens/diff/`.

## The E2E suites that exist

Run them from the assembly checkout named in each row. They need Playwright's Chromium. Pico runs one browser at a time, so run suites one after another.

| Suite | Command | Default target | What it drives |
| :--- | :--- | :--- | :--- |
| Menu integration | `node scripts/e2e-integration.mjs [<url>]` (menu-integration checkout) | local static server for `dist-integration` with the public CSP | home, flat Play and Test, touch, settings and theme switch, library, VR (IWER Quest 3), fake webcam, goldens |
| Integration with the API | `AEROBEAT_API_TOKEN=<token> node scripts/e2e-integration-api.mjs` (menu-integration checkout) | built page on `http://localhost:5173` | playlists from the real API, fallback, guest 403; the token is never printed |
| VR review pages | `node scripts/e2e-vr-visual-test.mjs [--journey=<name>] [<url>\|--local]` | `https://www.aerobeat-workouts.com/review/vr-visual-test/index.html` | BeatSaver search and import, Test and Play in VR, tracked hands, real Boxing punches, menu handoff, goldens |
| Theme review site | `node design/theme-demo/review-e2e.mjs [baseUrl]` | `https://www.aerobeat-workouts.com/review/` | index links, flat and VR menus, theme picker, fake webcam, goldens |
| Playlist review | `node scripts/e2e-playlist-review.mjs --playlist=<id>` or `--maps=<ids>` | the published game | every song of a playlist, full length at real speed in Flow and Boxing; each chart forced with `forcedDifficultyPackageId` (see below) |
| VR performance | `node scripts/perf-vr.mjs [--mode=flow\|boxing] [--input=test\|xr] [--budget-p95-ms=N]` | real `<aero-game>` in emulated Quest 3, CPU throttled 4x | XR frame time p50/p95/p99, spawn hitches, JS heap |
| VR judge cost | `npm run perf:vr-judge` | node, no browser | gameplay judge cost per frame; budget p95 8 ms |

The integration test needs a build first: `npx vite build --config vite.integration.config.js` writes `dist-integration/`. To test the published copy, pass `https://www.aerobeat-workouts.com/review/integration/`.

Each suite prints PASS or FAIL per step and a final `ORACLE ... PASS|FAIL` line, and exits 1 on failure. Paste that output into the `[complete]` report.

The older signed-build checks in `aerobeat-web-assembly/package.json` (`npm run test:browser`, `npm run test:bomb-core`, `npm run test:movement-replay` and others) also drive real journeys in Chromium. They use fixture cameras and poses. They do **not** compare goldens and do not prove physical phone or headset feel.

The chart service has its own E2E repo, `aerobeat-e2e-testing`. `npm run test:e2e` pushes real BeatSaver archives through AeroBeat's real intake and converter. A JSON shape check once passed an archive that intake then rejected, so shape checks are not accepted there either. See [Testing Strategy](../architecture/testing.md).

## Forcing a chart in automated runs

The game picks each song's chart from the athlete's rating, and the Difficulty select is gone. Automated journeys that need one exact chart use a **test hook**: a setting that only test scripts use and no menu control exposes.

- **`forcedDifficultyPackageId`** (built, `aerobeat-web-assembly` `main` since `70f8db9`, 2026-12-01): set this property on the `<aero-game>` element to a library package ID. Play uses exactly that chart with adaptive difficulty off. The playlist review E2E uses it for every chart and checks the playing package (`db8605e`, 2026-12-02); on builds without the hook it falls back to the old library select. `node scripts/e2e-vr-visual-test.mjs --journey=forced` checks the hook itself.
- **Chart override by name** (`?chart=Hard` or `element.setChartOverride('Hard')`): also forces the starting chart, never switches mid-song, and changes no rating and posts no play. It was committed as `1b8e4cd` with `--journey=chart-override`, but only on a local branch. As of 2026-12-02 it is not on GitHub or `main`: **not landed**.

A run with a forced chart proves that chart plays. It does not prove adaptive difficulty; the `adaptive`, `struggle` and `adaptive-webcam` journeys do that.

## Release gate tooling

Built on `aerobeat-web-assembly` `main` since 2026-12-01 (see [Release Process](release-process.md#release-tooling-status)):

- **Regression fixtures** (`releases/fixtures.json`): one common set of BeatSaver maps, pinned by version hash, used in every release check.
- **A release gates script** (`scripts/release/gates.mjs`) that runs the suites above against a candidate and collects golden diffs into one report.
- **Release performance gates** on emulated Quest 2: frame time, load time and memory, compared with the previous release.

## What counts as evidence

| Evidence | Counts? |
| :--- | :--- |
| E2E journey on the deployed URL, real network, output attached | Yes |
| E2E journey on a local build, when no deployed target exists | Yes, as local evidence |
| Screenshot diffed against a golden or candidate, metric and diff image attached | Yes, for visual states |
| Page loads with no console errors | No |
| Unit tests or a source-only check | Necessary, not sufficient |
| A screenshot with no diff | No |
| Emulated VR or fake camera | Yes for the journey; not a substitute for Derrick's headset or physical play |

## Related pages

- [Release Process](release-process.md)
- [Testing Strategy](../architecture/testing.md)
- [Recovery Runbook](recovery-runbook.md)

## Sources

- aerobeat-web-assembly/.plans/2026-11-30-aerobeat-verification-standard.md
- aerobeat-web-assembly/.plans/2026-12-01-release-process.md
- aerobeat-web-assembly/.plans/skill-draft-aerobeat-delivery.md
- aerobeat-web-assembly/package.json
- aerobeat-web-assembly/scripts/e2e-vr-visual-test.mjs
- aerobeat-web-assembly/scripts/e2e-playlist-review.mjs (origin/main `db8605e`)
- aerobeat-web-assembly/src/index.js (`forcedDifficultyPackageId`, commit `70f8db9`)
- aerobeat-web-assembly/scripts/perf-vr.mjs
- aerobeat-web-assembly/scripts/perf-vr-judge.mjs
- aerobeat-web-assembly/design/theme-demo/review-e2e.mjs
- aerobeat-web-assembly/design/theme-demo/goldens/manifest.json
- aerobeat-web-assembly/design/vr-visual-test-goldens/manifest.json
- aerobeat-web-assembly-menu-integration/scripts/e2e-integration.mjs
- aerobeat-web-assembly-menu-integration/scripts/e2e-integration-api.mjs
- aerobeat-web-assembly-menu-integration/design/integration-goldens/manifest.json
- aerobeat-web-assembly-release-tooling/.plans/2026-12-01-release-tooling.md
- aerobeat-e2e-testing/README.md
