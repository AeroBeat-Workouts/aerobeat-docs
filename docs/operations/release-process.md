# Release Process

This page explains publication, stable promotion and rollback. Development evidence covers **event times after December 31, 2026, 3:40 PM ET through January 1, 2027 at 3:40 PM ET**, regardless of record time. Published-release HTTP/version and GitHub observations retain their **December 12, 3:40 PM ET** date; these were not rerun. Newer staging and browser results are attributed to owning Leads, not rerun by the docs gardener.

## Current release state

**Retained 0.1.2 is the published stable release and rollback, not the current Live homepage (`577398238` / `vyNsy2sv`). 0.1.3 was skipped after a failed physical Quest check; build40 was never promoted. After earlier private candidates, 0.1.12 is staged for QA only.** Stable acceptance of 0.1.2 includes Derrick's explicit load-only exception, detailed below; do not describe every native gate as passing.

| Surface | Observed state |
| :--- | :--- |
| [Live root](https://www.aerobeat-workouts.com/) | December 12 historical observation: HTTP 200, product 0.1.2, commit `78466004896aa5b2e85f691d6e5749bd26d7a7a6`. Superseded at root by December 31 owner-recorded Live publications ending on `577398238` / `vyNsy2sv`; 48/48 installed Guest, unchanged Daily. No new numbered release or stable-alias promotion |
| [Latest release](https://www.aerobeat-workouts.com/review/latest/) | HTTP 200; same product and commit |
| [Kept 0.1.2](https://www.aerobeat-workouts.com/releases/0.1.2/) | HTTP 200; same product and commit |
| Staging `/review/release/0.1.2/` | HTTP 200; same product and commit |
| Kept `/releases/0.1.1/` | HTTP 200; product 0.1.1, build `44f69eaacb5aed9ef38289c972bd2f519fcb6d81` |
| Kept `/releases/0.1.0/` | HTTP 200; product 0.1.0, build `c6109d55abbdddc79458e08ffd8d31216f7b7ef4` |
| [Integration directory](https://www.aerobeat-workouts.com/review/integration/) | HTTP 200; older `integration-B1XsFaTu.js` / owner-recorded `3f2cd84`. `version.json` returns 403 |
| [Exact internal test entry](https://www.aerobeat-workouts.com/review/integration/integration.html) | HTTP 200; frozen build40 `integration-BFXara0H.js`, owner-bound assembly `faa0ffda`. Historical skipped 0.1.3 build; Quest failed, never promoted. Still served, not a current candidate |
| [Latest game development review](https://www.aerobeat-workouts.com/review/latest-game/integration.html) | January 1, 2:50 PM ET installation: Assembly `2da200ec8`, UI `8a7e4be`, renderer `54821ce`, entry `ede5aYLL`; 355 package matches before/after and seven public byte matches. Installed Guest gameplay/recovery passed 51/51 at 2:58 PM ET, zero page errors; exact hazard timing remains staged-renderer proof, not an installed Guest turn |
| [Latest UI mock review](https://www.aerobeat-workouts.com/review/latest-ui/) | Last recorded Demo update remains December 22: `79957cc5` / `index-ClPyy0EJ.js`, UI `efdc0303`, renderer `f1c9ad8b`. Later Game-only publications do not update this tuple or supply new Demo acceptance |
| [Private 0.1.4 Quest review](https://www.aerobeat-workouts.com/review/release/0.1.4/integration.html) | December 12 docs check: HTTP 200, RC1 `integration-BXyB3ftc.js`, metadata 403. Superseded by owner-recorded December 15 staging `d9f87cd4` / `integration-BWZTcaEM.js`; not a release or stable promotion |

**January 1 checkpoint: Latest Game and Live have separate authority.** Latest Game `2da200ec8` / UI `8a7e4be` / renderer `54821ce`, `ede5aYLL`, installed at **2:50 PM ET** after its own approval and staged checks. All 355 files matched immediately before and after, seven public files matched and installed Guest gameplay/recovery passed 51/51 at **2:58 PM ET** with no page errors. VR exit held 0:06 and re-entry resumed there; exact hazard timing remains staged-renderer proof. Guest cannot enter Mixed: its staged pause/restart/exit checks used synthetic Pro and no signed account. The staged report's 12/13 includes an invalid extra Boxing expectation; do not call it 13 passes. Rollback `a26acef3b` was verified 355/355. High-note clipping `7720723d0` remains build-only, with units, separate AR regression, theme checks and a separate decision pending. No install or bundling follows from that assignment.

**Live no longer has a blanket hold, but each switch was separately approved.** December 31's first switch selected `52814d32b` / `BvIAwMLJ`, not all Latest work. It passed 40/40 installed signed-out checks, including sign-in form load without submission. Only separately approved Webcam/hidden-label `866536a37` / `Bn5WXNkg` followed at **8:37 PM ET** (48/48 installed Guest), then Radio retry `577398238` / `vyNsy2sv` at **8:58 PM ET** (48/48). Daily remained byte-identical; old assets and entries were retained. The retry rollback is `Bn5WXNkg`. Earlier repeated-start audio failures held installation until five paired Expert double starts per build passed 55/55 each with zero audio errors; cause remains unknown. These are owner-attributed publications, not a new numbered release, stable-alias promotion, Demo update or RC clearance. Root HTTP/version rows above retain their December 12 observation date and are not current-root byte claims.

**Broad failures and Daily results stay on their builds.** January 1's `873588fe8` comparison ran all 62 stages separately, with 34 passing/28 failing stages on each build and 1,990/42/3 candidate versus 1,989/42/3 baseline named passes/failures/skips. `a26acef3b` versus `873588fe8` retained 1,990 passes, 42 failures and three skips on each, but passed only 33/62 versus 34/62 stages because PlayCanvas import failed before stage-35 assertions. The separate stage passed after a direct package link, without establishing the exact cause or making the broad suite green. Both performance builds installed separately and passed their own 36/36 Guest checks. The publisher's January 1 **5:39 AM ET** notice relayed 20/20 Daily workouts, 80/80 songs and the explicit **5:35 AM ET** freeze end on `424ab4a2` / UI `8a7e4be`, not these newer builds. Next block starts **11:00 PM ET**; scheduled January 2 request logging is future work, not a result or clearance. Physical performance, signed actions and current-build full workouts remain separate. See [January 1 menu evidence](../architecture/menu-design.md#january-1-current-menu-and-candidate-evidence).

**December 31 checkpoint (historical): installed is not staged.** Latest `0471f5427` / UI `fa5e2a0` / renderer `53aceab`, `BL7GgTNA`, installed at **3:20 PM ET** after fresh review and one-use GO. All 355 files matched on Chip, after transfer, twice immediately before publication and on staged/installed copies afterward; seven served files matched, pause cleared and Daily received both notices. Signed staged Half/Full checks showed hidden, airborne and fading states. Installed silent Guest Hard/Expert flat/emulated-VR checks passed 36/36 at **3:25 PM ET** with the exact entry hash and zero page errors; #2654 closed. Neither synthetic trigger/fade fixtures nor these short installed checks establish physical Quest or full-workout clearance. Rollback is `310dda016`. See [December 31 menu evidence](../architecture/menu-design.md#december-31-current-menu-and-candidate-evidence).

**December 31 cutoff (historical): approval is not an installation result.** Completed-song `14ac93f8f` / `Ak3OI_Jk` descends from `0471f5427`; 28/28 supplier/preview, 355/355 package and 36/36 staged silent Guest checks passed. One install was approved and Daily notified, but no installation or installed Guest result is recorded by this cutoff. Recheck all 355 files before and after; roll back to `0471f5427` on failure. Guest cannot prove signed activity posting. #2658 must use actual Latest and a separate GO. Yesterday's camera controls/Experiments did install at **4:33 PM ET**, followed by separate account/completion, chart, leaderboard and rendering steps. #569 installed on Game only; Demo parity remains separate. The provider review and standalone glove/knee tuners published independently without changing Latest Game. No Demo, RC or Live authority follows.

**Broad tests are known failed, not merely pending.** December 30's paired #2605 runs completed all 62 groups with the same 26 failing groups and 33 named failures. December 31's offline baseline and `310dda016` comparison matched all 1,927 outcomes over 82 files: 1,891 passed, 34 failed and two skipped. Focused staging passes and no-new-failure comparisons do not make the broad suite green. #1661's offline vendor-stub fix passed six tests with one optional original-audio rebuild skipped; #2506's missing test-context import was corrected and its offline persistence test passed. Do not infer original-audio rebuild coverage. The earlier `5979feba8` / `UsJce3YG` remains never-install. Physical Quest 2 #2605 averages stayed below 90 fps and did not settle stutters; those older build results do not recertify Latest.

**December 31 Daily clearance is build-bound.** The publisher attributes the owner's **5:36 AM ET** completion to 20/20 workouts on `f6494100a` / UI `fa5e2a09f`; the queue cleared explicitly afterward. This does not transfer to `0471f5427` or staged `14ac93f8f`. December 30's 20/20 and 80 song rows belong to `eeafad5b5` / `Ch4GcN3m`, outside this event window. The overnight reservation began around **11:25 PM ET** with an expected **5:45 AM ET** end, not automatic clearance. An estimated end, queue instruction, cleared pause or staged GO never replaces the owner's end notice.

**Latest policy and December 29 checkpoint (historical):** each approved Latest step needs its own integrated checks, independent GO, guarded installation, served-file verification and installed check. Pause expiry or a queue instruction alone is not authority; no Demo, RC or Live permission follows. December 28's Account and invite queue installed separately at **3:45/3:46 PM ET**, after signed staged QA, followed by installed invite verification. The **3:43 PM ET** audio handoff was staging only; `d209b18f` / `DEHIb80W` subsequently installed and passed a simulated two-song check without output-level measurement. Mixed, Early Spawn, pointer play, Upload Song, Profile, camera/HUD, bookmarks and history then installed in separately reviewed steps; their exact-build limits are in [December 29 menu evidence](../architecture/menu-design.md#december-29-current-menu-and-candidate-evidence). Latest is now `0c3fc1986` / UI `75b8974`, renderer `edd2f88`, `BL5NeCJS`, installed December 29 at **3:28 PM ET** after 78/78 internal checks, 355 file matches and six public HTTP 200 byte matches. UI advanced before Game; pause cleared and the Daily owner was notified before and after. Rollback is Moto `c65bdc002` / UI `11c4ba9`. Pin Latest through the authorized signed Boxing run and verified sign-out. That **3:45 PM ET** slot and **4:30–5:30 PM ET** installed-change checks are pending, not outcomes before this cutoff. Test-only `4a8787f45` passed 558/558 across 18 files; missing metadata/archive inputs still prevent a full-suite claim. Private `cg4q6` diagnostics and previews are not publication authority.

**Daily holds require an explicit owner end.** December 29's hold began at **4:50 AM ET** and covered Latest installs and heavy Chip tests until the Daily owner ended it. The estimated **10:30 AM ET** end was never clearance. The publisher's **10:10 AM ET** entry attributes completion at **9:56 AM ET**, 20/20 workouts on `CsbG4KRA` and account-2 sign-out to the owner; keep that dated workout result separate from later installations. An expired estimate, cleared deployment pause or staged GO cannot replace owner hold-end evidence. After a cached-file parse failure, the publisher reproduced the full Latest package on Chip internal storage at **12:35 PM ET** using pinned lockfile/build inputs and the original packaging timestamp, with all 355 staged files and six public checksums matching. The cause remained unknown. Keep future builds internal, recheck staging before installation and return unexpected differences to the decision owner rather than patching generated output.

**Offline deployment and rollback now include the worker.** `55c8ef085` / `Bf3EcSNb` installed at December 28, **3:10 AM ET**, with six served matches and correct worker/manifest types and `no-cache`. Its 27 installed assertions covered offline opening, downloads, playback and Daily after reconnect on desktop, phone-size and simulated VR using simulated access. To roll back to a pre-worker build, publish the retained removal file as `offline-worker.js`; deleting the worker is not the rollback procedure. Later update `4962b9f0` / `RNDVOVGp` installed at **10:49 AM ET**. The first ordinary reopen loaded the new copy while the old 72-file copy remained, then removed the old copy and reopened offline without retry. Desktop/VR passed 9/9 each; phone reached offline playback but did not complete the reconnect/Daily check. A later lowered-hands phone run passed on `2858555d2` / `CosVPlMQ`, not retroactively on RNDVOVGp. Publish each build's own worker and manifest before HTML and preserve its corresponding rollback. The folder-only Latest redirect was a separate publication, browser-verified at **12:11 PM ET**. None of these synthetic/stand-in checks is genuine account, audible media or physical-headset acceptance.

**December 27 preparation/RC/Live hold (historical; Live superseded only by the separate December 31 approvals above).** 0.1.13 preparation and RC still have no new clearance. The Coordinator's December 27, **5:18 AM ET** decision supersedes the earlier preparation queue. The combined profile/API release, including #2244, awaits Derrick separately. The publisher's nightly checkpoint is unverified, not a known failure: the ticket sampled the queue before 2:50 AM ET; December 26's 9,247/9,247 is the last finish it confirms. Later service-owner results belong to their own dated ledger, not inferred release clearance. When preparation is separately authorized, staging and promotion still require separate decisions after the clean nightly and subsequent server releases. Freeze exact Latest Assembly/supplier commits and trees at cut time, bump package and lock versions on the release branch, and verify real-API Search, chart readiness, sign-in and saved workout persistence. The approved short check includes desktop/phone Guest journeys, authorized Pro sign-in, camera scoring/Boxing Results and saved-workout reload/sign-out; Derrick separately checks physical VR entry, Flow timing/turns and Boxing contact/pause/resume/exit. Promote only the tested artifact on separate approval; retain stable 0.1.2 for rollback. Frozen 0.1.12 predates these fixes and remains QA-only. No authority to cut or promote follows from this documentation.

An earlier signed `e4ba33dd` run completed four daily songs and updated Personal history after accepted submissions. It is not current-build, all-combination or physical Quest certification. Later memory repairs passed bounded offline desktop/emulated play and installed Guest checks on their own builds; synthetic low-frame-rate play does not prove Quest stall removal. Demo remains on its separately recorded tuple. Radio is now published on Latest only: Derrick explicitly authorized it December 25 at 4:26 PM ET, and `c05eebf8` / UI `0918c461` installed at 7:00 PM ET as `BMOXox38`. Guest locks and four served matches passed; a genuine non-admin Pro API check reached 16 stations. Silent staged join/advance/quit fixtures and that API check are not signed installed browser playback, stats or badge acceptance, which remain unverified. No live media or physical headset claim follows. Later Radio countdown/warm-up fixes keep their own exact packages; pause diagnostic `4xbg7` and rare tracking-recovery/pause score reset `0d7dv` remain open. Stable 0.1.2, frozen QA-only 0.1.12 and physical/performance/RC/Live gates remain unchanged. See [dated menu evidence and owner sources](../architecture/menu-design.md#december-18-current-menu-and-candidate-evidence).

**December 17 candidate checkpoint (retained):** Lead467 staged **0.1.12 for QA only** at 5:20 AM ET: game `6a896a5c` / `integration-QFupfPMs.js`, with served index/version/bundle matching local bytes. It retains all 20 pins and the returning-Guest calibration repair from 0.1.11, adding the diagnostics guard and fixture. Targeted regression 1/1 and check, tuple verification and build 3/3 passed. The later staged Guest emulated-XR smoke covered Home → Search → Settings/four themes → Info → manual Flow Easy → Pause/Resume. Independent review noted a saber obscuring timing text and a cursor ring after Resume. This supersedes 0.1.10 as the current QA checkpoint, not stable 0.1.2. Preview v3 and wider Settings recovery on Latest are separate artifacts, not silently added to this frozen candidate. Full-workout, physical headset, listening, webcam, wireless and remaining release checks stay open. See [current menu evidence and sources](../architecture/menu-design.md#december-18-current-menu-and-candidate-evidence). This pass did not rerun HTTP or product checks.

**The heap exception is explicit, not an original-threshold pass.** December 15's paired 0.1.5 run passed load/frame checks but failed the XR Home heap comparison: 23.15 MB versus 19.5 MB, **18.7% above Live**, against the then-required 10% limit. At 4:41 PM ET the Coordinator accepted a **25 MB settled XR Home baseline** for 0.1.5 after reviewing warmup/garbage-collected samples; later candidate notes retain that accepted baseline. Size follow-up `jwr2w.8` is nonblocking. Preserve both the failed comparison and the separate baseline decision; do not describe them as an unchanged gate pass or a general waiver of load/frame checks. Source: integration plan, December 15 4:06/4:41 PM ET and 6:15 PM ET decisions.

Latest build identification has changed since pipeline source `74894604` removed older labels. December 17 owner checks matched served manifests and build labels for the Preview v3 pair. Use the exact recorded commits, not a remembered banner appearance, to identify a tested artifact; this pass did not inspect the pages.

December 12 historical observations showed root/latest/immutable 0.1.2 loading `integration-BPSfkvfe.js`. The current root was superseded by the separately approved Live publications above; this is not a current-root byte claim. The release metadata uses `product` for the game version; `version: 1` identifies the schema, not AeroBeat 1.0.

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

Before promotion, root can be the previous-stable control. After promotion, root is the candidate: use the kept previous release, never root against itself. For an authorized future candidate with previous stable 0.1.2 (0.1.3 was skipped; this example does not authorize promotion):

```sh
AEROBEAT_PERF_STABLE=https://www.aerobeat-workouts.com/releases/0.1.2/ \
  bash scripts/release/publish.sh verify-stable "$CANDIDATE_VERSION" --apply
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

## Skipped 0.1.3 and private 0.1.4 review history

The integration owner's December 5 checkpoint identifies frozen **build40**, clean source `faa0ffda` / `integration-BFXara0H.js`. The sole publisher's receipt `974d09ca` and parent review bind all 86 files and protected paths. Publication changed only the generated entry and main bundle relative to build39; root/latest/default index remained protected. Fresh HTTP checks confirm BFX at `/review/integration/integration.html`; the directory/default index still loads older B1XsFaTu. Accepted publication is not yet a release or gameplay/fidelity acceptance.

**Run52 passed 142/142 installed flat-guest checks**, zero page errors, using genuine recorded input and unchanged build40. It covered natural Between, once-only next-song advance, Pause/Resume, stopped Results and Home return in the same world. The owner viewed the actual Between/Results screenshots; physical-camera, physical Quest and pixel-fidelity acceptance are not implied. Earlier paid128 and IWER results remain historical build-bound evidence, not fresh full build40 acceptance.

**0.1.3 was skipped, not left awaiting a gate.** Derrick's physical Quest check failed, and he explicitly skipped 0.1.3 on **December 5 at 22:53 ET**, superseding the earlier 18:35 decision (`4e96d57f`). Build40 was **never promoted**. Run57 guest-flat's 142/142 remains historical evidence; paid/IWER automated acceptance remains **unproven, not passing**. The final automated attempt failed a guest Issue-category check before those cases. Source: Coordinator confirmation, December 7 at 15:43 ET, correcting the stale Round5 checkpoint. Private 0.1.4 followed that skip; the current 0.1.12 QA candidate is recorded above, not another build40 promotion gate.

**0.1.4 review history is artifact-specific, not a normal release.** The December 12 docs check of [its exact entry](https://www.aerobeat-workouts.com/review/release/0.1.4/integration.html) and directory alias found RC1 `integration-BXyB3ftc.js`; metadata returned 403. Lead467 later records 0.1.4 `d9f87cd4` / `integration-BWZTcaEM.js` staged and byte-verified on December 15 at 12:31 PM ET, followed by passing recorded-webcam/emulated-VR journeys and unresolved performance checks. This supersedes RC1 as a served-artifact observation, not stable promotion. RC1 was published for UI feedback only. Its recorded December 11 check failed the first Daily Flow song, Primo Victoria, at client PCM validation before playback; the other three songs were not attempted. Later separately staged RC2 was rejected; do not promote it.

**Newer pipelines are separate review surfaces.** Approved shared Home/Preview/Playing screens entered SDK and game intake on December 14. Home now starts at the newest daily; both Wrist and Confirm remain available; explicit calibration must take a fresh measurement. Lead467's installed recorded-webcam run on `1c5d0581` / SDK `2b9d1e2b` passed **171/171**, reaching gameplay and natural next-song advance. At the frozen 6:40 PM ET cutoff, installed `933ab006` / SDK `e65d844d` passed **208/208** recorded-camera steps: Header and Settings each required a new measurement and explicit Continue, with only the common countdown before Playing and Pause. These results do not prove physical webcam use, XR, listening, hits or full-Daily completion. Shoulder reach and text still need actual Latest review.

**Human feedback still blocks any whole-product claim.** December 14 Quest 3 testing reports freezes, a final-song load failure, Auto difficulty, lane/stance cues, VR Search/drag and HUD/stats problems. December 16 bounded title and settled Level checks supersede earlier clipping observations on their tested builds. Earlier emulated four-song results do not establish physical all-four-song acceptance, cold preparation, current controller/webcam behavior, high-energy performance or final visual approval. Earlier knee rejection and historical performance results are not cleared by newer source or narrow automation. The done rule requires usability on both Latest UI and Latest game, not internal checks alone. No new release-surface check or promotion was performed by this docs pass. See [Menu design](../architecture/menu-design.md#014-common-ui-kit-and-private-next-runtime).

Safe Harbor product direction was adopted December 3. New company curation remains stopped and existing scheduled dailies keep serving. December 5's approved shared-kit/Home v2 design does not itself deliver discovery or change access: replacement discovery Home and Boxing-to-Pro remain a coupled rollout, not current shipped entitlements.

## Open dependencies

The December 17 candidate is staged 0.1.12 `integration-QFupfPMs.js`. The release owner must reconcile current candidate gates and unaffected earlier evidence; emulated playlist completion does not clear physical setup, earned Auto progression, audio, webcam, wireless or performance checks. Earlier candidate results do not automatically recertify this artifact. Skipped 0.1.3 has no pending promotion action; its physical Quest check failed and its paid/IWER automated coverage remains unproven. Full sibling snapshot follow-up `fhst` remains outside the completed first tooling slice. Root security policy/authentication remain with the bsgen/API owner. The previous release-ledger omission is resolved below.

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
- Menu-integration: `.plans/2026-12-02-round5-real-menu.md` (historical `4e96d57f`, superseded by Coordinator's December 7 15:43 ET confirmation of the December 5 skip), `.plans/2026-12-05-common-ui-kit-014.md` and the physical Quest checklist, earlier `.plans/2026-12-01-menu-integration.md` for staged/public history.
- Current private P0 delivery: menu-integration `.plans/2026-12-07-workout-entitlements-p0.md` (`8319f8ff`) and `.plans/2026-12-07-daily-playlist-p0.md` (`931146c3`).
- Assembly `origin/main`: release-process/tooling plans, release ledger; assembly `.plans/2026-12-03-safe-harbor-execution.md` for adopted direction and pending design.
- December 23 Latest evidence: publisher successor `.plans/2026-12-11-shared-screens-release-candidate.md` in `.intake467` at `749f2187` (3:17 PM ET), including the 3:16 PM ET board publication checkpoint and separate earlier signed, Guest, Search, memory and video records. Separately, later-written dirty owner observations report the in-window 3:23 PM ET board Guest pass and 3:26 PM ET video shipment; these are not attributed to committed `749f2187`. Source cutoff December 23 at 3:48 PM ET excludes the 3:59 PM ET restart/performance entry and subsequent publication. See [Menu design sources](../architecture/menu-design.md#sources) for exact record and artifact boundaries; no public reachability or product check was rerun.
- December 21 Latest evidence: publisher successor `.plans/2026-12-11-shared-screens-release-candidate.md` in `.intake467`, `f2d0591f` (2:21 PM ET installed freeze), `69047a2d` (3:00 PM ET Guest review), `12159da8` (3:09 PM ET queue), `c6237a85` (3:39 PM ET queue). UI `.plans/2026-12-21-icon-controls.md` at `dcb0c54` separates installed Guest Settings from local synthetic profile/Personal checks. These local records were not checked for public reachability; queued hashes are not public citations. See [Menu design sources](../architecture/menu-design.md#sources).
- Historical December 20 Latest evidence: successor menu-integration `.plans/2026-12-11-shared-screens-release-candidate.md` in `.intake467`, inspected through the 3:30 PM ET checkpoint (`4190143f`), including the 3:25 PM ET served pair (`8372ec7f`). UI plan `c5f368d` supplies earlier Guest interaction results; later integration records supersede its pending ring-review state. See [Menu design sources](../architecture/menu-design.md#sources) for pins and evidence limits. December 18 authority remains policy history, not current-artifact certification. Stable authority remains the completed 0.1.2 record.
- Historical December 17 candidate and Latest evidence: menu-integration `.plans/2026-12-11-shared-screens-release-candidate.md`, 5:20 AM ET 0.1.12 staging, later Guest smoke/review and 3:35 PM ET Preview v3 checkpoint; UI `.plans/2026-12-08-shared-menu-screens.md`, installed #204 routes and 3:30 PM ET partial local recovery. See [Menu design sources](../architecture/menu-design.md#sources) for the consolidated build-bound inventory. Carried rows are not a full current release matrix; no physical acceptance is inferred.
- December 14 development evidence through the frozen 6:40 PM ET cutoff: menu-integration `.plans/2026-12-11-shared-screens-release-candidate.md`, menu-layouts `.plans/2026-12-11-home-preview-revision.md` and UI `.plans/2026-12-08-shared-menu-screens.md`. Human feedback: assembly `.plans/2026-12-14-quest3-playtest-feedback.md`. See Menu design for exact source changes and bounded results.
- GitHub release list/details and public HTML/version files checked December 12 at 15:40 ET.
