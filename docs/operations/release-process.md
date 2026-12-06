# Release Process

This page explains publication, stable promotion and rollback. Facts checked **2026-12-06, 15:36 ET**, for the daily pass since December 5 at 15:40 ET. Public HTTP/version and GitHub checks are fresh. Browser results are attributed to the owning Leads, not rerun by the docs gardener.

## Current release state

**0.1.2 is published and stable. 0.1.3 is not released; a bounded internal test build is served separately.** Stable acceptance of 0.1.2 includes Derrick's explicit load-only exception, detailed below; do not describe every native gate as passing.

| Surface | Observed state |
| :--- | :--- |
| [Stable root](https://www.aerobeat-workouts.com/) | HTTP 200; product 0.1.2, commit `78466004896aa5b2e85f691d6e5749bd26d7a7a6` |
| [Latest release](https://www.aerobeat-workouts.com/review/latest/) | HTTP 200; same product and commit |
| [Kept 0.1.2](https://www.aerobeat-workouts.com/releases/0.1.2/) | HTTP 200; same product and commit |
| Staging `/review/release/0.1.2/` | HTTP 200; same product and commit |
| Kept `/releases/0.1.1/` | HTTP 200; product 0.1.1, build `44f69eaacb5aed9ef38289c972bd2f519fcb6d81` |
| Kept `/releases/0.1.0/` | HTTP 200; product 0.1.0, build `c6109d55abbdddc79458e08ffd8d31216f7b7ef4` |
| [Integration directory](https://www.aerobeat-workouts.com/review/integration/) | HTTP 200; older `integration-B1XsFaTu.js` / owner-recorded `3f2cd84`. `version.json` returns 403 |
| [Exact internal test entry](https://www.aerobeat-workouts.com/review/integration/integration.html) | HTTP 200; frozen build40 `integration-BFXara0H.js`, owner-bound assembly `faa0ffda`. Accepted publication and intended 0.1.3 candidate, not yet a release or stable promotion |

Root/latest/immutable 0.1.2 load `integration-BPSfkvfe.js`. The release metadata uses `product` for the game version; `version: 1` identifies the schema, not AeroBeat 1.0.

[GitHub Releases](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/releases) lists three non-draft, non-prerelease releases, each with a web ZIP and tuple:

- **v0.1.2:** December 2, 22:00:30 ET; target `7846600`.
- **v0.1.1:** December 2, 11:46:12 ET; tag target `0950299`, build `44f69ea`.
- **v0.1.0:** December 2, 10:22:00 ET; tag target `6c7a7d8`, build `c6109d5`.

Tags, tuple records and built commits can identify different release steps. Use deployed metadata for the actual build, not a stale plan heading or tag alone.

## Terms

- **Assembly:** `aerobeat-web-assembly`, combining the game and sibling packages into the static browser build.
- **Tuple:** `releases/<version>/tuple.json`, recording exact component commits and versions.
- **Build stamp:** deployed `version.json`, recording product, build commit, time and component pins.
- **Released:** published to latest, an immutable kept copy and a GitHub Release.
- **Stable:** the release separately promoted to the site root.
- **CDN:** Amazon CloudFront, serving static files from S3.

## Hosting and ownership

The game opens at <https://www.aerobeat-workouts.com/>; the bare domain redirects to `www`. The same site serves legal/help/auth pages, review builds and kept releases. The bsgen/API Lead owns infrastructure, security headers and website `ops/deploy.sh`. The Release Lead owns assembly release tooling.

Operational commands run on pico with AWS CLI profile `aerobeat`. Never copy credentials into docs, artifacts or browser logs. Old Funnel/systemd previews are not the public deployment path. Website source can contain held changes: use the website owner's approved checkout rather than publishing its current main indiscriminately.

## Release policy

Derrick's numbered decisions in the assembly release-process plan override older draft wording.

- Product versions use `MAJOR.MINOR.PATCH`; the retired 0.0.x counter is not the current flow. The Coordinator decides minor bumps; Derrick decides the 1.0 launch.
- Siblings retain their own versions and exact tuple pins. The Release Lead owns candidate branches and admits proven work only.
- Fast-forward/frozen-main policy has recorded historical exceptions. Do not infer a clean canonical checkout from a successful deployment.
- Fixed freezes are policy; 06:00, 14:00 and 22:00 ET remain the proposed slots in the process plan. A target date is not publication evidence.
- **Standing approval, December 2 at 10:50 ET:** until revoked, fully gated releases may promote during rapid iteration. Promotion remains a separate `promote-stable --stable-approved` operation. Unfinished reviews and failed gates are not covered. The 0.1.2 load exception required a separate human decision.

### Gates, in order

1. Focused source tests and repository checks for included changes.
2. Candidate build, tuple and fingerprint verification. Bump the package version before building so the displayed version and staged product agree.
3. Local full journeys: menu, flat Play/Test, IWER VR, fake webcam, API playlists, pinned fixtures, screenshots and performance.
4. Publish versioned staging, then public E2E against the real API.
5. Publish latest, immutable copy and GitHub Release; verify the literal latest target.
6. Under applicable approval, promote root and run literal root checks plus genuine sign-in.

Screenshot comparisons use the existing 5% default; candidate captures are not human-approved goldens merely because comparisons pass. Emulated Quest 2/fake-camera results are not physical-headset acceptance.

### Startup comparison from 0.1.3

Derrick approved a new method on December 3 at 07:58 ET, **from 0.1.3 only**. Supply the previous-stable target using `--perf-stable=<dir-or-url>` to `gates.mjs`, or `AEROBEAT_PERF_STABLE` for the publisher. The existing runner measures six fresh sequential runs: stable/candidate, three pairs. Candidate load median must be at most 20% above stable median. Every individual observation must remain within 60000 ms; all frame/heap/error checks remain binding. Keep all six raw results and reject missing or failed controls.

Before promotion, root can be the previous-stable control. After promotion, root is the candidate: use the kept previous release, never root against itself. For a future 0.1.3 root with previous stable 0.1.2:

```sh
AEROBEAT_PERF_STABLE=https://www.aerobeat-workouts.com/releases/0.1.2/ \
  bash scripts/release/publish.sh verify-stable 0.1.3 --apply
```

The Release Lead reports 40/40 source tests and a real six-run tooling check: stable 0.1.1 median 7883 ms, candidate fixture 0.1.2 median 6057 ms, all 24 non-load rows passing. This proves the tooling boundary on existing fixtures, not product 0.1.3 acceptance. It does not retroactively change frozen 0.1.2.

## Release tooling status

The first tooling slice completed December 2. Read current assembly scripts and `docs/release-checklist.md` before operating. Commands default to dry run unless `--apply`.

| Tool | Purpose |
| :--- | :--- |
| `scripts/release/version.js` | Semantic version changes; build writes version metadata |
| `scripts/release/tuple.js` | Candidate, tuple write/pin/verify and freeze |
| `releases/fixtures.json` | Short/long maps and daily API fixtures |
| `scripts/release/gates.mjs` | Repo/build/E2E/screenshot/performance gates; reports under `.tmp/release-gates/<v>/` |
| `scripts/release/perf-release.mjs` | Existing performance runner, including the approved paired method from 0.1.3 |
| `scripts/release/notes.js` | Brief player notes and component versions |
| `scripts/release/publish.sh` | `stage`, `release`, `verify`, `promote-stable`, `verify-stable` |

Sequence: cut proven source; write/pin/verify the tuple; write notes; run local gates; stage and run public staging gates; release and verify latest; finish the freeze/ledger; then separately promote and verify stable under approval. Slip required failing checks rather than silently waiving them. `stage` writes versioned staging; `release`, not `stage`, updates latest.

## Release 0.1.0

0.1.0 shipped the shared 3D menu, two themes, API daily playlists with BeatSaver fallback, Library, playlist runs, continuous VR handoff and adaptive difficulty. It disclosed that sign-in only worked on integration review. Build `c6109d5` was published December 2 at 10:22 ET and initially promoted at 10:37 ET. Its immutable copy is not patched with later fixes.

## Release 0.1.1

0.1.1 fixed release-path sign-in and added the separate VR Boxing chart without knee strikes. Owner-reported root integration passed 135/135, performance passed, and genuine sign-in passed 4/4 each at root and immutable. The literal `verify` and `verify-stable` wrappers were not invoked for this historical release; explicit public integration/performance/HTTP checks supplied verification. Keep that distinction.

## Release 0.1.2

Published December 2 at 22:00:30 ET, frozen build `7846600`. It adds Friends/birthday/SMS consent controls, uploaded/shared music playback, removed-song handling, theme gameplay colours and account-controlled developer diagnostics. See [published notes and known issues](../releases/changelog.md#012).

The first root verification failed on an encoder-asset connection error and triggered rollback. The original failure remains preserved; later HTTP success did not identify its cause. Subsequent startup failures were also retained rather than hidden.

**Final acceptance, December 3:** Derrick's 07:58 ET decision accepted only the startup-load metric using morning medians 8384 ms (immutable 0.1.2) versus 8656 ms (stable 0.1.1). Release promoted the unchanged kept build at 08:06:34 ET. Literal root verification then passed **163 functional checks, eight comparisons (worst 2.28%) and all non-load metrics**, but native load **11954 ms remained FAIL against the unchanged 5829 ms reference**. Menu/play p95 were 19.2/24.5 ms; heap 18.3/35.1 MB; errors were empty. Record the human exception separately, not as an all-green native run.

The integration owner subsequently passed genuine sign-in **8/8**, four each on literal root and immutable 0.1.2, with real Cognito return and rendered paid state. Release records completion and cleanup by 08:35 ET. Its matrix is 5/5 verified including the explicit exception, not five native gate passes. The docs gardener's fresh HTTP/version checks confirm the installed stamps, not a rerun of those browser journeys.

## Integration and 0.1.3 are not released

The integration owner's December 5 checkpoint identifies frozen **build40**, clean source `faa0ffda` / `integration-BFXara0H.js`. The sole publisher's receipt `974d09ca` and parent review bind all 86 files and protected paths. Publication changed only the generated entry and main bundle relative to build39; root/latest/default index remained protected. Fresh HTTP checks confirm BFX at `/review/integration/integration.html`; the directory/default index still loads older B1XsFaTu. Accepted publication is not yet a release or gameplay/fidelity acceptance.

**Run52 passed 142/142 installed flat-guest checks**, zero page errors, using genuine recorded input and unchanged build40. It covered natural Between, once-only next-song advance, Pause/Resume, stopped Results and Home return in the same world. The owner viewed the actual Between/Results screenshots; physical-camera, physical Quest and pixel-fidelity acceptance are not implied. Earlier paid128 and IWER results remain historical build-bound evidence, not fresh full build40 acceptance.

**Revised decision, December 5 at 18:35 ET (`4e96d57f`):** Derrick accepted unchanged build40 on what passed. Run57 guest-flat passed 142/142; paid and IWER automated acceptance remain **unproven, not passing**. The final automated attempt failed a guest Issue-category check and never reached paid/IWER. **The sole remaining 0.1.3 gate is Derrick's physical Quest check**, using `.plans/2026-12-05-013-quest-check.md`. After his PASS, the Coordinator authorizes the sole publisher to promote that exact build. No further 0.1.3 driver-fix run is required; no Quest PASS or promotion is recorded at this pass.

**0.1.4 remains private.** Common-kit guest Flow baseline `a19cb5cf` is pushed, not publicly deployed. Actual14 verified genuine calibration, saved return, Search → Preview → native Flow with advancing audio in one world. Actual15 observed Pause/Resume and saved/native Music/SFX changes but retained its overall FAIL on a terminal-state witness mismatch. Results was then ported to the shared kit, with 161 affected source checks and fresh16 build passing; the genuine16 journey is next, not a completed runtime pass. Accounts/VR, remaining play controls and Derrick's per-screen golden approval are still separate gaps. Never rebuild this private tree as 0.1.3. See [Menu design](../architecture/menu-design.md#current-013-evidence-not-release-acceptance).

Safe Harbor product direction was adopted December 3. New company curation remains stopped and existing scheduled dailies keep serving. December 5's approved shared-kit/Home v2 design does not itself deliver discovery or change access: replacement discovery Home and Boxing-to-Pro remain a coupled rollout, not current shipped entitlements.

## Open dependencies

Under Derrick's revised decision, only his physical Quest check remains before the Coordinator can authorize exact build40 promotion. Paid/IWER automated coverage stays explicitly unproven, not an outstanding full-suite requirement or a retroactive pass. Full sibling snapshot follow-up `fhst` remains outside the completed first tooling slice. Root security policy/authentication remain with the bsgen/API owner. The previous release-ledger omission is resolved below.

## Rollback

Never overwrite a published release. Rollback separately promotes an older kept version under approval and repeats post-promotion checks. Preserve 0.1.1, 0.1.0 and legacy 0.0.158.

The publisher now force-copies kept **non-asset** objects after website deployment, invalidates the CDN and verifies public product/full commit before success. This fixes an observed S3 sync omission of older same-size files; upload exit zero alone was not proof of rollback. Hashed assets retain the website deployer's existing immutable cache handling. Release records genuine forward and rollback readback checks. Metadata verification does not replace full root/sign-in checks or prove every old header repaired.

Use the website owner's approved pin when its current main contains held work; release 0.1.2 used isolated website `198e13a`. Root deployment preserves review and immutable paths. Legacy `/releases/0.0.158/` uses absolute assets and only works after root promotion; semantic releases play in place.

### How a 0.0.x release ships today

This heading is retained for old links. The pre-semver flow used `build:friend-game`, a signed bundle manifest and immutable local snapshots. Preserve those snapshots; do not run the retired `version:patch` flow on current main. The old HTML release-proof tag is not live version authority.

## Ticket board and source discrepancies

The [AeroBeat GitHub Project](https://github.com/orgs/AeroBeat-Workouts/projects/1) mirrors Beads. Beads remain authoritative; source merge alone is not shipped Done. Release owns `scripts/ticket-board/releases.json`.

The previous omission is **resolved**: Release correction `a7a96ca7`, present in checked assembly `origin/main` **`ed098982`**, records 0.1.2's confirmed released tickets and stable date December 3. Candidates remain empty; no 0.1.3 release is recorded. This is ledger reconciliation, not a new game deployment.

Canonical assembly is dirty and diverged; no sibling branch or worktree was changed. Evidence priority for this pass: actual GitHub/public deployment, current release-tooling and Round5 plans, then timestamped `origin/main` records. Older tooling completion/proposal/menu headings still describe obsolete states. Candidate images, source suites and local builds are not installed or human approval evidence.

## Related pages and sources

- [Release notes](../releases/changelog.md), [status](../architecture/status-2026-11.md), [verification](verification-standard.md), [recovery](recovery-runbook.md).
- Release-tooling: `.plans/2026-12-02-release-0.1.2.md` (08:35 completion), `.plans/2026-12-03-paired-load-check.md`, README rollback/operator instructions.
- Menu-integration: `.plans/2026-12-02-round5-real-menu.md` (revised Quest-only decision `4e96d57f`), `.plans/2026-12-05-common-ui-kit-014.md` and the physical Quest checklist, earlier `.plans/2026-12-01-menu-integration.md` for staged/public history.
- Assembly `origin/main`: release-process/tooling plans, release ledger; assembly `.plans/2026-12-03-safe-harbor-execution.md` for adopted direction and pending design.
- GitHub release list/details and public HTML/version files checked December 6 at 15:36 ET.
