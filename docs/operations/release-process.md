# Release Process

This page explains how AeroBeat reaches the public site and how to roll it back. Facts are as of **2026-12-02, 15:40 ET**. Public HTTP and GitHub checks were made at 15:38–15:39 ET; browser test results below are attributed to their owning Leads, not rerun for this docs pass.

## Current release state

**0.1.0 and 0.1.1 are published releases. Stable at the site root is 0.1.1.** The morning snapshot that described 0.1.0 as an unpublished candidate is obsolete.

| Surface | Observed state |
| :--- | :--- |
| Stable root, <https://www.aerobeat-workouts.com/> | HTTP 200; `version.json` reports 0.1.1, build commit `44f69eaacb5aed9ef38289c972bd2f519fcb6d81` |
| Latest release, <https://www.aerobeat-workouts.com/review/latest/> | HTTP 200; same 0.1.1 version and build commit as root |
| Kept release, <https://www.aerobeat-workouts.com/releases/0.1.0/> | HTTP 200; `version.json` reports 0.1.0, build commit `c6109d55abbdddc79458e08ffd8d31216f7b7ef4` |
| Kept release, <https://www.aerobeat-workouts.com/releases/0.1.1/> | HTTP 200; same 0.1.1 version and build commit as root |
| Staging, `/review/release/0.1.0/` and `/review/release/0.1.1/` | Both HTTP 200; version files match their respective kept releases |
| Integration review, <https://www.aerobeat-workouts.com/review/integration/> | HTTP 200; newer bundle `integration-DFFb80pa.js`, identified by its owner as source `963ad1d`. Its `version.json` returns 403; do not identify this review build as stable 0.1.1 or a released 0.1.2 |

[GitHub Releases](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/releases) lists two non-draft, non-prerelease releases:

- **v0.1.0**, published 2026-12-02 **10:22:00 ET**. Tag target `6c7a7d8`; attached `aerobeat-0.1.0-web.zip` and `tuple.json`.
- **v0.1.1**, published 2026-12-02 **11:46:12 ET**. Tag target `0950299`; attached `aerobeat-0.1.1-web.zip` and `tuple.json`.

A tag identifies the release record, not necessarily the build commit. Use the deployed `version.json` for the actual built source. Root and latest load `integration-Ddn1EKpt.js`; immutable 0.1.0 loads `integration-Cms6zLQx.js`.

## Terms

- **Assembly:** `aerobeat-web-assembly`, which combines the game and sibling packages into the static browser build.
- **Tuple:** `releases/<version>/tuple.json`, recording component commits and package versions for a release.
- **Build stamp:** deployed `version.json` records the product version, build commit, build time and component pins. Older 0.0.x builds used a compiled `FRIEND-GAME-CPU-<version>-<hash>` stamp.
- **Released:** published to `/review/latest/`, `/releases/<version>/` and a GitHub Release.
- **Stable:** the release promoted to the site root. Publishing and stable promotion remain separate operations.
- **CDN:** Amazon CloudFront, serving the static files from S3.

## Hosting and ownership

The game opens at <https://www.aerobeat-workouts.com/>; the bare domain redirects to `www`. The same site serves `/legal/`, review pages and kept releases. The private S3 bucket permits CloudFront access. The bsgen/API Lead owns site infrastructure, security headers and `aerobeat-website/ops/deploy.sh`. Release tooling lives in the assembly repo and is owned by the Release Lead.

Operational commands run on pico with the AWS CLI profile `aerobeat`. Never copy credentials into docs, plans, release artifacts or browser logs. The old Tailscale Funnel and systemd preview servers are not the current public deployment path.

## Release policy

Derrick approved the process on 2026-12-01. The numbered decisions in the assembly release-process plan override its older draft text.

### Versions and branches

- Product versions use `MAJOR.MINOR.PATCH`, starting at 0.1.0. The 0.0.x counter is retired.
- Minor versions cover visible features; the Coordinator decides minor bumps. Patches cover fixes. Derrick decides the 1.0 public launch.
- Each sibling keeps its own version. Its Lead bumps it when its bytes change; the tuple pins its exact commit.
- Work lands on topic branches. The Release Lead owns `release/<version>` and admits only proven work.
- Policy calls for fast-forwards without merge commits and frozen mains matching the tuple. The Release Lead recorded an exception for 0.1.0, which first joined menu-integration and main using merges. Do not infer a clean or frozen canonical checkout from a successful deployment.
- Fixed freezes are policy; 06:00, 14:00 and 22:00 ET remain proposed in the process plan. The current menu integration checkpoint targets 0.1.2 at 22:00 ET, not an already-published release.

### Released versus stable

Releasing publishes latest, the immutable copy and the GitHub Release. It does not itself change root.

**Standing approval, 2026-12-02 10:50 ET:** until revoked, Derrick authorizes promotion of every fully gated release, including its public staging E2E, during rapid iteration. The Release Lead still runs the separate `promote-stable --stable-approved` operation, retains every immutable copy and reports promotion to the Coordinator. This supersedes the earlier instruction to leave root at 0.0.158; it is not permission to promote unfinished review builds.

### Gates, in order

1. Focused source tests and repo checks for each included change.
2. Candidate build, tuple verification and release fingerprint checks.
3. Local full journeys on the candidate: menu, flat Play/Test, emulated VR, fake webcam, API playlists, regression fixtures and screenshot comparisons (5% default against accepted goldens).
4. Publish staging under `/review/release/<version>/`, then run public E2E against the real API.
5. Publish the release, then public checks on `/review/latest/` and the displayed version.
6. Promote stable under the applicable human approval, then public checks at root.

Performance is a release gate: emulated Quest 2 frame time, load time and memory. A software-emulated headset is not physical Quest evidence. Candidate screenshots are not Derrick-approved goldens merely because their comparisons pass.

## Release tooling status

The first tooling slice is complete (Release Lead checkpoint, 2026-12-02 12:40 ET; epic `aerobeat-web-assembly-otnf`). Read the current scripts and `docs/release-checklist.md` in assembly before operating them. Commands default to dry run unless `--apply`.

| Tool | Purpose |
| :--- | :--- |
| `scripts/release/version.js` | Semantic version changes; the build writes `version.json` |
| `scripts/release/tuple.js` | Candidate creation, tuple write/pin/verify and freeze |
| `releases/fixtures.json` | Pinned short/long maps and API daily regression fixtures |
| `scripts/release/gates.mjs --version=<v> [--url=<url>]` | Repo checks, candidate build, E2E, screenshots and performance; reports in `.tmp/release-gates/<v>/` |
| `scripts/release/perf-release.mjs` | Performance measurements; no more than 20% regression from the prior release baseline, with generous software-render absolute ceilings |
| `scripts/release/notes.js` | Brief player notes plus collapsed component versions |
| `scripts/release/publish.sh` | `stage`, `release`, `verify`, `promote-stable`, `verify-stable` |

The intended sequence is:

1. Cut the candidate from proven source; record its Beads in the ticket-board ledger.
2. Write and pin the tuple, commit it, then verify each sibling against the pin.
3. Write `releases/<v>/notes.md` with What's new and Known issues.
4. Run local gates. If required checks fail, slip rather than silently waive them.
5. `publish.sh stage <v> --apply`; run public staging gates.
6. `publish.sh release <v> --apply`; run `publish.sh verify <v> --apply`.
7. Finish the freeze record, close shipped Beads and update the release ledger.
8. Under approval: `publish.sh promote-stable <v> --apply --stable-approved`, then `publish.sh verify-stable <v> --apply`.

`stage` writes the versioned staging path. `/review/latest/` is written by `release`, despite older plan wording that assigns it to `stage`. Human approval and the gate rules are not bypassed by invoking a script.

## Release 0.1.0

0.1.0 shipped the shared 3D menu, Frutiger Aqua and Frutiger Aero, API daily playlists with BeatSaver fallback, local Library, playlist runs, VR menu-to-song handoff, adaptive difficulty and sign-in entry points. Theme selection is paid-only. See the [published notes](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/releases/tag/v0.1.0).

The Release Lead records local gates passing on build `c6109d5` after the overnight failures and morning candidate re-cuts. It was staged, released at 10:22 ET and promoted stable at 10:37 ET. It is now a kept rollback release, superseded at root by 0.1.1.

**Known release-specific issue:** sign-in only worked on the integration review page. Release 0.1.0 explicitly shipped with that issue in its notes; 0.1.1 fixes the release-path callback. The old 0.1.0 copy is not rewritten to contain the fix.

## Release 0.1.1

0.1.1 fixes sign-in return paths and gives VR Boxing a separate chart without knee strikes and with more time between opposite-hand punches. Its published notes retain the flat scene-change limitation; a newer hosted-flat review build is not evidence that the immutable release contains that later work.

The Release Lead's completed checkpoint reports:

- Root public integration **135/135**, using corrected test `44bbd4e`, report `.tmp/release-gates/0.1.1/public-20261202-170041/report.md`.
- Root performance PASS: load 5953 ms; menu XR p95 19.1 ms; play XR p95 25 ms; heap 17.9/34.8 MB. These are software-emulated figures.
- bsgen/API Lead's real Settings → Sign in → Cognito → shared callback → requested page journey: **4/4 at root and 4/4 at immutable 0.1.1**, website runner `d6d17de`; staging previously passed 4/4.
- Local affected gates passed across reruns. The `verify` and `verify-stable` wrappers were **not invoked literally**; explicit public integration, performance and HTTP checks supplied boundary verification. Do not claim those wrapper commands passed.

Root includes the own-side/denser Boxing change, reliable hosted Play and the separate 200 ms VR Boxing chart. Theme colour/track-floor changes were not included. Conversion changes require generated or reprocessed song packages.

## Newer integration staging is not a release

The menu integration plan's 15:36 ET checkpoint identifies public source `963ad1d` at `/review/integration/`. It reports core **121/121**, My Music **53/53**, and seven candidate screenshot comparisons at 0.47–2.44%. Its live acceptance count is **11/15**, with Friends/onboarding/birthday, SMS, DMCA and developer-panel behavior still pending. The full older signed-in journey hit unfinished birthday setup and is not green. These results do not certify a released 0.1.2 or replace stable 0.1.1 evidence.

## Open dependencies

The release-path sign-in blocker is fixed in 0.1.1 and has owner-reported real callback checks at root and the immutable release. Root security policy and authentication remain the bsgen/API Lead's responsibility; future candidates still need public checks under their deployed policy. Full sibling snapshots (`fhst`) and the newer integration feature proofs remain follow-ups, not claims of completed work.

## Rollback


Never overwrite a published release. Rollback is a separate approved stable promotion of an older kept version with the same post-promotion checks. Keep both 0.1.0 and 0.0.158 rollback copies.

`/releases/0.0.158/` was copied from the old root on 2026-12-01 at 17:07 ET. Its absolute `/assets/` references mean it works only after promotion to root. Releases from 0.1.0 use relative paths and play in place. Root deploys preserve `/review/*` and `/releases/*`.

### How a 0.0.x release ships today

This heading is kept for old links; the process is historical, not the current release path.

The pre-semver process used `npm run build:friend-game`, a signed `friend-game-bundle-manifest.json`, immutable local snapshots such as `.tmp/cpu-r158-verified-4ac9ba3`, and website `ops/deploy.sh`. Preserve those snapshots. Do not run the retired `version:patch` flow on current main. The older HTML `aerobeat-release-proof` tag was stale (0.0.153 while the game was 0.0.158); never use it as the live version authority.

## Ticket board

The [AeroBeat GitHub Project](https://github.com/orgs/AeroBeat-Workouts/projects/1) mirrors Beads. Beads remain authoritative; edit the Bead, not its mirrored issue. A ticket is Done only after shipping in a release that passed its E2E, not merely because source merged.

The Release Lead owns `scripts/ticket-board/releases.json`: `candidates` controls Release candidate, `released` controls Done, and `stable` records promotion dates. At this pass, `origin/main` records 0.1.0 and 0.1.1 as released and stable on 2026-12-02; `candidates` is empty. The empty candidate map does not mean the newer integration work has shipped.

## Source discrepancies and evidence limits

- The canonical assembly checkout is behind `origin/main` and has unrelated dirty work. This pass used remote-tracking `origin/main` (`fce36ee`) plans and ledger, not its stale checked-out plans. No sibling checkout or branch was changed.
- The release-process heading still says DRAFT; its later numbered decisions and standing approval are the operative policy. Original root-publish and per-release human-gate text predates those decisions.
- The 0.1.0 proposal still describes a future candidate and old root. It is historical intent, not current deployment evidence.
- The 0.1.0 release notes list tuple assembly `8873b04`, its deployed stamp is `c6109d5`, and its tag targets `6c7a7d8`. For 0.1.1, tuple/build commit `44f69ea` differs from tag `0950299`. These identifiers describe different release steps; keep them distinct. Full sibling snapshot follow-up `fhst` remains outside the completed tooling slice.
- Old tooling text says `stage` updates latest; the current script/checklist reserves latest for `release`.
- The integration plan's top status still calls its queue 0.1.1, while its newer checkpoint names the 0.1.2 target. Use the timestamped checkpoint and actual published releases, not that stale heading.
- Newer integration goldens remain candidates, and several feature checks remain pending. HTTP/version checks in this docs pass are not a new browser or physical-headset acceptance run.

## Related pages and sources

- [Release notes](../releases/changelog.md), [current status](../architecture/status-2026-11.md), [Verification Standard](verification-standard.md) and [Recovery Runbook](recovery-runbook.md).
- Assembly `origin/main`: `.plans/2026-12-01-release-process.md`, `.plans/2026-12-01-release-tooling.md`, `.plans/2026-12-01-release-0.1.0-proposal.md`, `scripts/ticket-board/releases.json`, release scripts and checklist.
- Release-tooling checkout: `.plans/2026-12-01-release-tooling.md`, completed checkpoint 12:40 ET.
- Menu-integration checkout: `.plans/2026-12-01-menu-integration.md`, current checkpoint 15:36 ET.
- `gh release list` and release details on `AeroBeat-Workouts/aerobeat-web-assembly`, remote tags, and public HTML/version files checked 2026-12-02 15:38–15:39 ET.
