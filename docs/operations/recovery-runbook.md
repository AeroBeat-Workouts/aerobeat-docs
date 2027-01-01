# Recovery runbook

Use this page to bring AeroBeat back after a production-halting issue or after agent sessions are wiped. It says what runs where, how to republish each piece, how to restart the agent Leads, and how to confirm everything is healthy again.

Facts are as of 2026-12-01 unless dated otherwise. Where a procedure is planned but not built, this page says so. The [Known gaps](#known-gaps) section lists what you cannot yet recover from the docs alone.

## December 14: recover the reconciled catalog and zero-wait public worker

The assigned Spark B/C variant batches have drained. The recovered December 14 ledger reports 9,162 fully regenerated songs and 562 pending, including unresolved bases and held selectors. Keep new base leases stopped and held inputs held. Existing packages stay served until replacements are written. Non-catalog claims and compute keep priority. Reconcile actual stored outputs with the fresh ledger; completed-file counts alone are not cache readiness or athlete playback proof.

The December 14 dependency repair and separately authorized join-only recovery are historical; that allowance is spent. The ordinary December 15 refresh completed at **4:38 AM ET**. Its newer heuristic target **1.2.8** requires regeneration of all 9,724 converted bases, so the older 562-pending count is not current-target readiness. At **12:11 PM ET**, four sleeping workers and no ready jobs established no renewed throughput. The installed claim checker admits only the approved shared Spark B catalog slot, not Blender C. Marker eligibility is not processing. Do not force another inventory, retry held songs or restart workers for diagnostics. Preserve the exact original held identity separately from normalized lookup IDs; use the [dated API checkpoint](../architecture/generated-chart-service-api.md#december-14-drained-batches-reconciled-ledger-and-zero-wait-overflow) and owner plan for the current target.

**December 18 scheduled recovery:** after Backend2 restored the locked dependencies, the ordinary 4:00 AM ET run completed at **4:38:08 AM ET**, exit 0, and copied and renamed the ledger on Spark B. The 4:38:04 AM ET ledger reconciled 146,057 records minus one takedown: **146,056 eligible**, comprising 9,725 converted, 136,179 remaining and 152 failed. The remaining count includes 121,073 missing and 15,106 queued or running.

Heuristic 1.2.8 still needs regeneration of all 9,725 bases (9,663 analyzed, 62 unresolved). Zero popular entries classified as missing is not proof that all are converted. This supersedes the failed December 17 scan and dated December 15 totals, not the playback or current-target readiness gaps.

**December 20 scheduled recovery:** the ordinary service exited 0 at **4:37:26 AM ET** after copying and renaming the ledger on Spark B. The Coordinator received the exit result for the file-only claim. This supersedes December 19's DNS failure (`EAI_AGAIN`, exit 1 before reconciliation or transfer), which fell within the reported Pico Wi-Fi outage; no manual retry or worker launch was used.

The fresh ledger balances **146,000 eligible** after one takedown: **9,726 ready + 136,122 remaining + 152 failed**. Remaining means 121,019 missing and 15,103 queued or leased. All 9,726 ready bases still need variant work under heuristic 1.2.8, including 62 unresolved. The 9,664 analyzed bases need **173,237 selections**: 9,599 need all 18, and 65 need seven (every Flow setting plus Boxing with turns off and knees on). The known outstanding count is 697 lower than December 18, not a count of conversion attempts or completed playback.

**December 21 scheduled recovery:** the ordinary transfer to Spark B succeeded at **4:37:56 AM ET**. The newer ledger balances **146,042 eligible = 9,726 ready + 136,164 remaining + 152 failed**, after one takedown. Remaining means **121,061 missing + 15,103 queued or leased**: 42 more missing than December 20, not 42 conversion attempts. The variant backlog is unchanged: all 9,726 bases need heuristic 1.2.8 work; 9,664 analyzed bases require **173,237 selections = 9,599 × 18 + 65 × 7**, with 62 bases unresolved. These counts supersede the December 20 inventory, not its playback limits.

Continue scheduled monitoring and history review only. The **7:30 AM ET** report and 12 scheduled playlist entries do not prove publication. The transfer does not authorize conversion, a manual scan, worker restart, forced transfer or new playback; none was reported. Scheduled history entries remain distinct from verified publication records. See the [December 21 scheduled recovery and variant backlog](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/54a753c/.plans/2026-12-10-beatsaver-spark-prebake.md).

**December 22 scheduled failure:** December 21 remains the last verified ledger. The new inventory read **146,070 records across 1,491 pages**, not an eligible count. At **4:36:16 AM ET**, the service exited 1 before reconciliation or transfer because Node could not load `@aerobeat/web-contracts` from `musical-variants.js` (`ERR_MODULE_NOT_FOUND`). Its dependency directory was absent; offline resolution also failed for content authoring. `--preserve-symlinks` cannot restore missing packages. The reason for their disappearance remains unknown.

Backend3 owned recovery; the monitoring Lead was not authorized to reinstall or retry. This failure did not invalidate the dated December 21 ledger or authorize worker activity. Source: locally inspected service owner plan's December 22 failure record.

**December 23 scheduled recovery:** the automatic run finished at **4:38 AM ET**, with reconciliation and transfer to Spark B, without a manual retry. The **4:37:57 AM ET** ledger supersedes December 21: **146,106 eligible = 9,761 ready + 136,190 remaining + 155 failed**, after one takedown from 146,107 entries. Remaining means **121,119 missing + 15,071 queued or running**. Heuristic 1.2.8 regeneration still needs **9,182 analyzed bases and 50 unresolved bases**. This restores the scheduled count, not playback, worker ordering or permission to force another scan. The record does not establish why the earlier dependencies disappeared or identify a repair cause. Source: locally inspected service owner plan's December 23 scheduled recovery record.

**December 24 scheduled recovery:** the ordinary **4:38 AM ET** run exited 0. Its **7:31 AM ET** report reconciled 146,164 records across 1,492 pages minus one takedown: **146,163 eligible = 10,854 ready + 135,154 remaining + 155 failed**. Remaining means **121,176 missing + 13,978 queued or running**. Ready increased by 1,093 from December 23; zero popular entries classified as missing is not whole-catalog readiness or playback proof.

The old 1.2.8 report still lists **10,325 pending bases = 10,277 analyzed + 48 unresolved**. Sparks A/C now convert **1.2.15**; the owner corrected the ledger's `reportedVariantVersion` to 1.2.15 for the **December 25, 4:00 AM ET** run. That is a reporting correction, not permission to repair already published songs. Never feed the old pending count to `split-catchup.mjs`; published-song repair requires a separate decision. Source: locally inspected service owner plan's December 24 ledger and target-correction records. No manual recovery action was performed for this documentation.

**December 25 scheduled recovery:** the automatic run finished at **4:38 AM ET**, exit 0. The **7:31 AM ET** owner report balances **146,209 eligible = 12,546 ready + 133,508 remaining + 155 failed**, after one takedown from 146,210 maps across 1,492 pages. Remaining means **121,222 missing + 12,286 queued or running**. Ready increased by **1,692** since December 24; no popular maps classified as missing is not whole-catalog readiness or playback proof.

The reporting switch actually took effect: this is the first **1.2.15** backlog, **12,142 pending bases = 12,094 analyzed + 48 unresolved**. It is not comparable with December 24's 1.2.8 count and authorizes no published-song repair. Never feed the pending list to `split-catchup.mjs`. Source `5f066f6` removes the daily Spark B ledger copy; its **first scheduled run without that copy is December 26 at 4:00 AM ET**, not a completed December 25 no-copy run. Existing Spark B files were left alone. Source: locally inspected service owner plan at **`cb44899`**.

**December 26 scheduled recovery:** the automatic run finished at **4:39 AM ET**, exit 0, and was the **first completed run without the Spark B copy**. It read 1,493 pages and 146,280 maps minus one takedown: **146,279 eligible = 14,243 ready + 131,881 remaining + 155 failed**. Remaining means **121,293 missing + 10,588 queued or running**. Ready rose by **1,697** since December 25. The 1.2.15 backlog is **12,890 bases = 12,844 analyzed + 46 unresolved**, up 748. These counts establish neither conversion order nor current/hold-cleared output or playback. The no-copy result supersedes yesterday's scheduled-only wording; existing Spark B files remain untouched. Source: locally inspected service plan **`bb4d5d4`**. No manual scan, copy, retry or worker action was performed for this documentation.

**December 27 partial-run recovery:** the 4:00 AM ET job refreshed the catalog, then failed at **4:36 AM ET** because it borrowed AWS dependencies from a removed checkout. Source **`d506a8b7`** gives `ops/spark-prebake/` its own package manifest and lockfile; a fresh checkout now needs `npm ci` in that directory. The owner reran the second half against this morning's catalog, not the full timed job. The repaired report balances **146,341 eligible = 16,832 ready + 129,354 remaining + 155 failed**, including **7,999 queued or running**; **15,203 bases** await 1.2.15 variants. No popular maps are missing. Ten tests passed with the job's `--preserve-symlinks` flag. December 28 at **4:00 AM ET** is the first full scheduled test of this repair; do not describe December 27 as an uninterrupted scheduled success. The December 13 and 17 holds remain. Source: locally inspected service plan **`baf0f7ad`**. No recovery action was performed for this documentation.

**December 28 full scheduled recovery:** the **4:00 AM ET** job completed autonomously in **39 minutes**, the first full timed run since dependency repair **`d506a8b7`**. This supersedes December 27's partial-rerun status, not its recorded failure. The ledger balances **146,391 eligible = 18,986 ready + 127,250 remaining + 155 failed**; remaining includes **7,860 queued or running**. No popular maps are missing. **16,511 converted songs** await 1.2.15 variants. The December 13 and 17 holds remain unchanged; ledger completion establishes neither playback nor permission to resume held work. Source: frozen service plan **`14b41995`**. No manual job or recovery action was performed for this documentation.

**December 29 partial-run recovery:** the scheduled **4:00 AM ET** count step failed because borrowed AWS dependencies were gone. Repair **`e1b1fad`** gives it its own copy; the owner reran the count by hand at **5:09 AM ET**. The resulting ledger balances **146,508 eligible = 20,225 ready + 126,128 remaining + 155 failed**, including **13,083 queued or running**. No popular songs are missing. **17,714 songs plus 46 unresolved** await 1.2.15 variants. The December 13 and 17 holds remain unchanged. This supersedes December 28 inventory totals, not the new scheduled failure: the **next scheduled run** is the first test of this dependency repair. Source: frozen service plan **`917e58e6`**. This documentation ran no job or repair.

**December 30 full scheduled recovery:** the automatic job passed at **4:40 AM ET**, the first scheduled success since the December 29 own-copy fix **`e1b1fad`**. This supersedes the pending timed check, not December 29’s recorded failure and manual rerun. The ledger balances **146,616 eligible = 22,550 ready + 123,911 remaining + 155 failed**, including **10,759 queued or running**. No popular songs are missing. The 1.2.15 backlog is **20,085**, including **46 unresolved**. December 13 and 17 holds remain unchanged. This is inventory evidence, not playback or clearance to resume held work. Source: frozen service **`bfadbdcf`**. This documentation ran no job or repair.

**December 31 scheduled recovery:** the automatic job passed at **4:40 AM ET**. The new ledger balances **146,654 eligible = 25,541 ready + 120,958 remaining + 155 failed**; remaining includes **7,766 queued or running**. No popular songs are missing. The 1.2.15 backlog is **23,076**, including **46 unresolved**. December 13 and 17 holds remain unchanged. These supersede December 30 inventory totals, not playback limits or held-work decisions. This documentation ran no job or repair.

**January 1 scheduled recovery:** the automatic job passed at **4:40 AM ET**. The ledger balances **146,706 eligible = 27,697 ready + 118,854 remaining + 155 failed**, including **8,102 queued or running**. No popular songs are missing. The 1.2.15 backlog is **25,232**, including **46 unresolved**. December 13 and 17 holds remain unchanged. These supersede December 31 inventory totals, not playback limits or permission to resume held work. This documentation ran no job or repair.

The installed package-timeout correction separately distinguishes retryable provider failure from explicit denial: a timeout is not permission to weaken safety checks. See the [December 16 API update](../architecture/generated-chart-service-api.md#december-16-playlist-media-and-retryable-package-checks) for the narrow safe-cache condition and untested fault-injection boundary.

Interactive public BeatSaver work now has a separate dedicated Spark B worker and AWS routing at **zero wait**, plus the deployed private minute recheck. Scheduled deliveries were verified. The AWS owner's December 16 record confirms a natural EC2 launch on December 15 at 6:33:59 PM ET, not worker readiness, completed conversion or recovery of a lone public request without another POST. Those remaining checks still need passive observation. The proposed thirty-second grace is **off**. Do not deploy another candidate, enable grace, run a forced job or restart the public worker if its planned idle exit occurs. Recover only with Backend2 and the current assignment, not the generic backfill wrapper. See [current processing delivery](../architecture/generated-chart-service-api.md#december-14-drained-batches-reconciled-ledger-and-zero-wait-overflow), the service's `2026-12-10-beatsaver-spark-prebake.md` and the AWS adapter's active `2026-12-13-spark-first-overflow.md`.

## December 12: recover review automation separately from releases

The automatic latest pipeline owns only `/review/latest-game/` and `/review/latest-ui/`. Game review combines `menu-integration` with current UI `main` in a throwaway build; its UI pin can differ from Root's committed supplier pin. UI review combines `menu-layouts` with UI `main`. Neither page is a stable release. Read each entry's `latest.json` and matching `status.json` before attributing a failure or screenshot. The December 15 pipeline correction removes developer/build/test-status prose from athlete-facing Latest pages while retaining the 2D VR emulator link; machine-readable source and test records remain separate. Do not restore the old banner to diagnose a build. This pipeline change is not a passing product test.

The owner records both user services, `aerobeat-latest-deploy` and `aerobeat-latest-test`, active after the December 11 deferred update window. On recovery, inspect their current status and logs under `~/.cache/aerobeat-latest/` before restarting anything. The deploy loop checks heads every minute, retains the previous good page on build failure and publishes only its own prefixes. Test-state changes are batched to the owning Leads; a new publication or pending label is not a passing test.

**Historical December 23 checkpoint (superseded below):** the publisher records Latest Game **`ec01788a`** with UI **`9232a019`** installed at **3:26 PM ET**, with all four served files matched. Its video-border correction passed three source checks and independent staged VR review; this is not physical-headset acceptance. The preceding Game **`50e15cd6`** installed Guest check passed at **3:23 PM ET**, superseding the earlier pending state. The latest in-window automatic-test extension is **5:00 PM ET**. Historical December 22 Game `06b64673` / Demo `79957cc5` pins and the 6:00 PM ET pause are not current Game or hold truth. This checkpoint reports Game-only publications, not a fresh Demo update or automatic deploy-worker restart. Expiry is not new clearance.

Resume only under the publisher's current Coordinator/Backend3 admission on Spark D, CPU-only unused cores, preserving the **48 GiB guard** and at least **20 GiB available**; pause again at **Pico heap 3.3 GB**. The earlier admission checkpoint required Guest verification before separate video-border, saber and later work. Guest and video-border results are now recorded above; no later saber installation is established within this cutoff. Radio is a separate Pro-only candidate: it still needs a verified server loop, reconciled pins, approved station hours and an explicit “publish Radio.” Setup and 403 recovery must be served before enforcement. These are owner recovery limits, not permission for the docs gardener to run product checks or publish.

Pipeline `d0658c40` installs the tested Game first and checks Demo against that Game's UI and renderer. Offline fixtures cover changed/stale UI, pause, lock and Demo rollback, plus nested supplier resolution; they do not cut a release. Preserve the exact approved current tuple and owner-provided rollback inputs. The old `wky7j` stage **`0a224bd2`** was installed December 22 at **3:46 PM ET**; its earlier empty-Home comparison was superseded by reviewed offline Home/Preview captures and a guarded installed Guest Preview. Later signed playback advanced naturally, and the December 23 Flow Easy daily completed separately on **`682f3348`**. Neither result clears every build, mode or daily cell. See [current playback boundaries](../architecture/playlists-and-curation.md). Current source: locally inspected publisher plan **`749f2187`** through December 23 **3:16 PM ET**, plus later-recorded observations at **`9e78fb58`** reporting **3:23/3:26 PM ET** results. The **3:59 PM ET** restart/performance entry is outside the frozen **3:48 PM ET** cutoff and is not new recovery clearance in this pass.

**December 24 current checkpoint:** Latest Game **`beb7a474`** installed webcam Boxing at **2:34 PM ET**, following Winter **`d99a70f9`** at **1:39 PM ET** and rows/±60° **`4267c66f`** at **12:14 PM ET**. Each matched all four served files and passed installed Guest Home → Preview after its own staged checks and independent review. Their publication pauses cleared. The separate knee-page incident was clarified by Derrick and the Coordinator cleared publishing at **1:34 PM ET**. A silent local/offline Guest playback probe is not live-service or saved-knee recovery acceptance.

The publisher's next step was webcam Flow **`b0291bb5`** / Flow **`a4fc3db6`**, then separately queued VR timing, lane/Ghost and supplied glove work. Use guarded Cookie as load permits; the currently recorded Spark A fallback is CPU **16–19**, **2 GiB**, one job, start at **109 GiB available**, yield at **103 GiB** or phase exit, and wait for the first staged song after restart. These newer owner limits supersede the historical Spark D/Pico thresholds above for this intake; they are not a hardware assignment or authority for the docs gardener. The replacement menu still needs tested pins. Recent still requires live **`bpla8.1`** confirmation and fresh approval. Radio remains unpublished: early-cut/quit failures, server recovery, clean nightly, reconciled pins, natural finishes, remaining product/access checks, approved hours and explicit publication authority remain separate gates.

The offline Normal PotD sweep paused at **11:59 AM ET** for rows/Winter, with **14/24 workouts and 56/56 ordered songs** complete on exact copy `integration-DW6_s4uD.js`. It must resume only after publisher/Coordinator clearance in the existing Cookie slot; newer production bundles do not inherit those results. See [playback boundaries](../architecture/playlists-and-curation.md). Source: locally inspected publisher plan **`a6d194f7`** through December 24 **3:11 PM ET**, and service plan's **12:05 PM ET** sweep record, inside the frozen **3:40 PM ET** cutoff. No product action was performed for this docs pass.

**Historical December 25 checkpoint (superseded below):** the December 24 pending-Flow state above is historical. Webcam Flow `b0291bb5` shipped at **3:43 PM ET**, followed by separate VR timing, lane/Ghost, equipment, AR, menu and phone steps. Latest Game subsequently reached Assembly **`0f55941a`** / UI **`b0ac7901`**, bundle **`DuPMbuts`**, with Search installed December 25 at **2:59 PM ET**. Four served hashes matched and the pause cleared. Installed desktop Guest and short emulated VR Flow passed at **3:08 PM ET**, but loaded album art hid the phone's return-to-top arrow. The installed Search row remains **failed**, despite successful tap behavior and retained filters; no rollback was authorized.

Replacement UI **`867a0d59`** on the same Assembly built **`BmLe_eBu`** (`126cbda9`). Ordinary phone fixtures without covers do not resolve that defect. At **3:32 PM ET**, fresh review of the exact publisher build's loaded-cover captures found the complete ring/chevron visible and tap returning to the first folded results. After Coordinator GO, UI **`867a0d59`** / **`BmLe_eBu`** installed at **3:39 PM ET**, with four served hashes matched and the pause cleared. Installed phone retesting was dispatched, but Cookie load **24.86** refused Guest before launch. Resume only the existing postflight and scoring checks, **without reinstalling**, then the separately queued song/long-scroll, subtitle, sky and logo steps. The predecessor's visual failure is not a replacement pass; staged captures and matching served files do not establish completed installed checks. Admission remains guarded Cookie with load below 20; historical Spark allocations are not current claims.

Recent's earlier server prerequisite was confirmed live and the new history UI installed as **`0bea7eb4`** at **6:25 AM ET**. Synthetic signed-in desktop/emulated VR history passed; a logged Guest rerun passed after intermittent saber texture errors did not recur. Their cause was not proved fixed, and synthetic histories do not prove real account writes. The offline Normal sweep finished **24/24 workouts, 96/96 ordered songs** on the unchanged `integration-DW6_s4uD.js` copy, not newer Latest. December 25 live Easy/Normal/Hard daily checks are split across exact builds; none gains the others' credit. See [playback boundaries](../architecture/playlists-and-curation.md).

Release planning now names proposed **0.1.13**, not a released version. Latest must finish first; staging and promotion still require separate explicit GO, clean nightly/server checks and the exact frozen tuple. QA-only 0.1.12 predates current fixes; Live 0.1.2 remains rollback. Radio remains unpublished and requires its own current owner acceptance and explicit publication decision. Source: locally inspected publisher plan **`b5677750`** through December 25 **3:39 PM ET**, and service plan **`cb44899`**, within the frozen **3:40 PM ET** cutoff. This docs pass performed no product or recovery action.

**December 26 current checkpoint:** the previously pending December 25 **3:46 PM ET** installed Search postflight succeeded; later steps supersede the old arrow/long-scroll pending state. Latest Game is cover-cache Assembly **`315b1cf87`** / UI **`2135851`**, bundle **`tHogg2ub`**, installed at **10:48 AM ET** after fresh review, four served matches, installed Guest and short emulated Flow. Both phone Library visits showed six matching Daily covers, with different Search art. That verifies visible artwork, not cache hit rate.

Radio did receive separate explicit publication clearance on December 25 and installed as **`c05eebf8`** / UI **`0918c461`** at **7:00 PM ET**. Guest locks and a paid non-admin Pro 3 API check passed; signed Pro browser Preview, stats/badges and live media playback were not verified. Subsequent countdown/song-change and warm-up fixes have silent staged checks and short installed emulated Flow results, not signed installed Radio or physical-headset acceptance. The older “Radio remains unpublished” paragraphs above are historical, not current recovery gates.

Cookie remains stopped until the Coordinator explicitly clears it; do not inspect its scratch state or restart interrupted jobs on presumed recovery. At **3:29 PM ET**, the publisher was separately assigned a CPU-only headless browser on Spark D under Backend3's claim: CPUs **10–19**, nice 19, idle I/O, **4 GiB**, stopping below **109 GiB available** or above **load 14**, away from the uploader. This is the publisher's bounded allocation, not a claim or action authority for the docs gardener. Preview's retained build passed both phones, desktop and emulated VR, but its dry run stopped on changed UI-main parent pins. Restacked UI **`9ac18e00`** was building at **3:32 PM ET**, **not installed**. Finish its staged checks and fresh review, then guarded installation and served postflight under the current owner's clearance. Fever, Station and later signed screens remain separate queued steps; source preparation is not installed acceptance.

Recover the existing interrupted Fever work only after applicable clearance; do not duplicate an already completed build. Proposed **0.1.13**, QA-only **0.1.12**, stable **0.1.2** and historical RC remain separate. Source: locally inspected publisher plan **`84f7b833`** through **3:32 PM ET**, within the frozen December 26 **3:40 PM ET** cutoff. Current live Daily results and per-build limits are in [playback boundaries](../architecture/playlists-and-curation.md). No product or recovery action was performed for this documentation.

**December 27 current checkpoint:** Latest Game is **`a710bfd47`** / UI **`1c38e6c`**, bundle **`BjmESxMs`**, installed at **3:18 PM ET** after fresh review and Coordinator GO. All four served files matched and the pause cleared; installed Pro verification remained open. Phone Preview, later mobile screens, signed rotation and webcam recovery were installed in separate earlier steps. The December 26 staged-only Preview and older Game tuple above are historical.

At **3:30 PM ET**, Chip slot 2 had returned to the input owner for that installed Pro check. **No new Chip work or further installation** until the Coordinator clears it. The active-theme font/spacing candidate **`CnxTRTNI`** is private: cold Setup review passed, but signed Home navigation timed out and switches, Aqua comparison and geometry checks remain. Saber and the new Radio patch are later separate steps. The private R3 song-change comparison is not approved for installation or measured speed acceptance. Do not reinstall earlier packages over newer parents.

Spark B returned to Apex at **10:51 AM ET**. Cookie remains stopped. Historical Spark D/B or Chip windows above are not current claims or permission to restart work. Proposed **0.1.13**, RC and Live preparation are on hold; the combined profile/API release awaits Derrick separately, while Latest work remains bounded by its own clearance. The December 27 nightly completion was unverified in the publisher's last explicit nightly record, not established failed; keep that separate from the repaired catalog ledger. Sources: locally inspected publisher plan **`2e2abe28`** and service plan **`baf0f7ad`**, within the frozen December 27 **3:40 PM ET** cutoff. This docs pass performed no recovery, deployment or product test.

**December 28 current checkpoint:** the December 27 font, saber, Radio and installed-Pro pending notes above are historical. Latest Game reached **`a478cd636`** / UI **`a1b7375`**, bundle **`DjdE9J5y`**, at **3:22 PM ET**. Six public files matched, its pause cleared, and installed Left→Left and Left→two-arm Flow checks both reached play. Create's same-upload ready/edit/delete path and sign-out were verified separately. This is bounded owner evidence, not a general release or headset pass.

Account/Progress remains **staged, not installed or cleared** at the **3:40 PM ET** cutoff. Links-off **`CQeyVhPy`** (Game **`6f853b012`** / UI **`819fdec4`**) retained rollback, passed focused checks and matched all 355 files. Bring athlete QA and staged checks to the Coordinator for GO; verify the UI first before Game installation. Invite activation **`655af273a`** is a separate step on that exact pair, not implied by the links-off stage. Enabled stage **`WLkBa9Kf`** passed 7/7 with 355 matching files. A test-only fixture reached **229/239** with ten host failures still open; neither it nor the earlier 155 distinct retry-split next-song passes is a single full unit-suite pass. The separate audio-pin comparison pair was delivered, not installed; it still requires restacked QA and staged song two with audio before its own GO.

For offline-worker rollback, a pre-worker build needs the retained removal script published as **`offline-worker.js`**; deleting the worker is not the rollback. The installed worker update's first ordinary reopen passed with old storage retained and no retry. Preserve the exact current owner rollback files rather than reconstructing an older install. On December 29, hold Latest installs and heavy Chip tests from **4:50 AM ET** until the Daily owner explicitly ends its run (estimated **10:30 AM ET**); the estimate alone is not clearance. Notify the Daily owner before and after authorized installs.

Chip's work drive dropped at **6:14 AM ET** after a hub over-current fault and recovered in software at **6:32 AM ET**. No recurrence was logged through **10:40 AM ET**, but the cause was not fixed. The interrupted Normal Boxing workout was rerun in full. Account 2's lost session could not be confirmed signed out; a new session's verified sign-out revokes only itself. All later sign-outs were verified. Do not represent software recovery as hardware repair or the lost session as revoked. These facts establish no current machine claim or permission to restart other owners' work.

Sources: frozen publisher **`cf036084`** plus uncommitted owner observations through **3:32 PM ET**, and service **`14b41995`**, within December 28 **3:40 PM ET**. Proposed **0.1.13**, QA-only **0.1.12**, stable **0.1.2**, Demo and historical RC remain distinct. This documentation performed no deployment, browser test or recovery action.

**December 29 current checkpoint:** the prior Account/invite/audio staging notes above are historical. Account links-off installed at **3:45 PM ET** on December 28, then invite activation separately at **3:46 PM ET**; installed invite checks passed at **3:48 PM ET**. The **3:43 PM ET** byte-matched audio-stage handoff led to separate Game **`d209b18f4`** / **`DEHIb80W`** installation at **3:52 PM ET**. Its installed simulated-VR/stand-in-account check passed at **4:01 PM ET**: both workers answered, song two advanced with the expected duration, no full decodes or page errors. Output level was not measured. Later **`698e1003f`** repeated a bounded synthetic song-two check, not whole-playlist or speed acceptance.

Latest subsequently reached **`0c3fc1986`** / UI **`75b8974`**, renderer **`edd2f88`**, entry **`BL5NeCJS`**, installed December 29 at **3:28 PM ET** after its own GO. All 355 staged files and six public responses matched. Its installed Workout Interrupted, hand-colour and webcam-disconnect follow-ups were scheduled after this pass's **3:40 PM ET** cutoff and remain pending here. Keep it pinned through the owner's signed Boxing run and verified sign-out. That run was scheduled for **3:45 PM ET**; earlier attempts verified sign-out but did not verify Miss, Good and Great. Do not infer a product defect from their timeouts or authorize a retry from this documentation. No Demo change was reported.

The Daily end condition is supported by an actual owner report, not the estimated **10:30 AM ET**: the publisher's **10:10 AM ET** record attributes Daily completion at **9:56 AM ET** and account 2 sign-out to 4a82, then frees Chip slot 1 under a **preview-only exception**. This is not blanket authorization for heavy tests or installs; each later installation required its own clearance. The service records server-side retirement of all account 2 sessions at **4:12 AM ET**, including December 28's unverified session, and another server sign-out at **4:22 AM ET**. Later sign-outs were verified. Preserve the earlier uncertainty as history, not current session state.

Chip's separate December 29 bad cached read is **not a repaired-drive claim**. The disk file was good; an in-memory copy contained a bad 16 KiB stretch. The USB path is a likely, unproved cause. An idle 5.7 GB reread found no recurrence but did not reproduce build load; SMART health was not checked. The publisher subsequently reproduced all 355 staged files and six published hashes on Chip internal storage using pinned inputs and the original timestamp. Cached/direct reads of 7,455 files agreed. Future publisher builds stay on internal storage and staging is checked again before install; Daily kits require direct and ordinary read comparison. These are owner procedures, not permission for the docs gardener to alter hardware or rebuild products.

Sources: frozen publisher **`d668cbf9`** and service **`917e58e6`**, within December 29 **3:40 PM ET**. Proposed **0.1.13**, QA-only **0.1.12**, stable **0.1.2**, Demo and historical RC stay distinct. The 18-file test-only mp25v selection passed **558/558 without skips** on one current source selection, but the full suite still needs verified metadata and the retained archive; no missing music was fetched or counted as a pass. This documentation performed no recovery, product test, hardware action or deployment.

**December 30 current checkpoint:** Latest Game is **`fbb6a9afe`** / UI **`91dbfc872`**, entry **`D6S0ch0P`**, installed at **2:49 PM ET**. Nine installed silent emulated-VR Half/Full/Off turn checks passed, including destination rotation and samples through 250 ms after the cuts. All 355 package files were rechecked immediately before installation and six public responses matched. This is not a physical Quest or full Daily result. The older December 29 signed-Boxing hold is no longer current: Good, Great and Miss with combo reset passed at **3:56 PM ET**, sign-out was verified, and the seven installed interruption/reconnection/hand-colour checks passed separately. Same-session keyboard position memory remains open; physical Quest 2 Boxing still waits for Derrick after January 5.

Earlier December 30 installs separately delivered Guest calibration/Add Song, approved speed work, account P3, camera-error recovery, VR recovery and bookmark covers. Camera recovery passed 8/8 installed checks; VR recovery passed 42 browser assertions; covers passed 34/34 on its exact predecessor. Do not pool these results into one full-product acceptance claim. Account tests blocked automatic merge writes and did not invoke checkout or paid Manage; Derrick’s paid-admin check remains separate.

**Keep staged and test-only packages separate.** Game **`01557b706`** / UI **`eb909fabb`**, entry **`DODbb2dG`**, is staged for calibration centering and menu controls. Basic desktop, phone-size and emulated-VR checks passed, but supplemental wrist-beaker capture stopped on load. Retain the package for fresh review and separate install GO; do not install from a scheduled quiet slot alone. **`5979feba8`** / **`UsJce3YG`** is test-only for hitch comparison: never install it. Its supplier command stopped at **24/26** on two reproduced pre-existing file-list failures; later groups did not run on that revision. Earlier paired all-stage comparisons likewise retained failures and heap exhaustion, not a green suite. Preserve current comparison/rollback packages until their owners release them.

The December 30 Daily owner reported actual completion at **10:22 AM ET**, twenty ordered runs on **`eeafad5b5`** / **`Ch4GcN3m`**, and verified later sign-outs after all account 2 sessions were retired server-side at **4:09 AM ET**. Neither the estimated end nor that earlier build’s playback credit certifies current Latest. Each subsequent installation required its own GO and before/after Daily-owner notices. At the **3:28 PM ET** source checkpoint, Chip’s next quiet slot was reserved for two wrist rows only; no other builds or unit runs during that window, and capture must await the trace owner’s release. Historical slot or hardware allocations are not current authorization.

Continue the publisher’s internal-disk build procedure and immediate preinstall checksum check; the USB issue above is not proved repaired. Sources: frozen publisher **`6a8ebf43`** and service **`bfadbdcf`**, event cutoff December 30 **3:40 PM ET**. Proposed **0.1.13**, QA-only **0.1.12**, stable **0.1.2**, Demo and historical RC remain distinct. This documentation performed no recovery, product test, device action or deployment.

**December 31 current checkpoint:** Latest Game **`0471f5427`** / UI **`fa5e2a0`** / renderer **`53aceab`**, entry **`BL7GgTNA`**, installed at **3:20 PM ET**. The combined New Year’s and Half/Full lane change passed signed staged checks and fresh review. All 355 files were rechecked twice immediately before publication and on installed/staged copies afterward; seven served files matched. Installed Guest passed **36/36** silent checks at **3:25 PM ET**, across af9 Hard and aa3 Expert in flat and emulated VR, with the exact entry hash and no page errors. The separate completed-song stage **`14ac93f8f`** / **`Ak3OI_Jk`** passed 28/28 supplier/preview checks, 355 package checks and 36/36 staged Guest checks but was **not installed**. Its one-install approval was recorded; actual installation, fresh before/after checksums and installed Guest verification remained next. Guest checks do not prove signed activity posting. Later #2658 work must restack on the actual confirmed Latest. Do not publish an older stage over newer parents.

The overnight Daily completed at **5:36 AM ET**: **20 ordered four-song runs / 80 song checks / 20 Results** on Game **`f6494100a`** / UI **`fa5e2a09f`**, entry **`CdaAhEQP`**, not the newer Latest. Account 2’s sessions were ended server-side at **11:16 PM ET** on December 30; every later sign-out was verified. The Daily now runs just after its midnight ET change (1:00 AM ET during daylight saving), with preparation at **11:25 PM ET**. Installs, API deploys, live-song repairs and heavy Chip work wait for the explicit Daily-done note, not an estimated end. The observed **2:30 AM ET** server maintenance overlapped this run without visible effect; **169 API checks returned 200**, which does not relax that hold for future deploys.

Earlier staged calibration/menu controls installed December 30 at **4:33 PM ET**. Flow blade-tip scoring installed separately at **8:32 PM ET** and its bounded installed replay checks passed. Browser-owned Resume/Quit after Meta plus a second Review tab remains **unresolved**, awaiting Derrick’s clarification and separately approved physical traces; the automated HOME attempt ended XR too early and is not a reproduction. Keep existing recovery logic rather than forcing exit on blur or silently requesting a new XR session.

The October prototype **0.0.158 was retired** after Derrick’s explicit December 30 decision. The owner verified and retained its private 60-file archive, withdrew only its public prefix and invalidated only that path. Both old entries returned 403 without a fallback, while root, Latest and stable 0.1.2 remained byte-identical HTTP 200. Do not use this obsolete prototype as the current recovery target or republish it from historical instructions. Related README/plan follow-ups **7fxd and rrih are closed as obsolete**, not waiting on device acceptance.

Use internal storage and fresh staged checksums for publisher builds; the earlier USB fault is not proved repaired. Historical hardware slots are not current claims. Sources: publisher owner record through December 31 **3:25 PM ET** and service December 31 Daily/ledger record, event cutoff **3:40 PM ET**. Proposed **0.1.13**, QA-only **0.1.12**, stable **0.1.2**, Demo and historical RC remain distinct. This documentation performed no deployment, recovery, browser or device action.

**January 1 current checkpoint:** Latest Game **`2da200ec8`** / **`ede5aYLL`** installed at **2:50 PM ET**, verified **355/355** files immediately before and after and seven public byte comparisons. Installed signed-out Guest passed **51/51** at **2:58 PM ET**, including standard Hard/Expert desktop and emulated-VR play plus pause/restart and VR exit/re-entry. A transient internal pause-timestamp warning cleared on restart and remains a separate follow-up. Exact bomb/wall reveal timing belongs to the staged synthetic renderer evidence, not those Guest checks. High-note clipping correction **`7720723d0`** is **build-only, not installed**; do not recover to it or bundle it without the owner’s separate decision.

The previous snapshot’s staged-only **`14ac93f8f`** state is superseded by the later-recorded December 31 **3:40 PM ET** installation and **3:44 PM ET** installed Guest pass. Subsequent approved steps delivered hand colors, hit-word readability, Privacy, provider fallback, Webcam recovery, Radio recovery, themed controls, measured glove recovery and VR allocation changes. Each installation had its own package and Guest evidence; do not pool them into complete-product acceptance. Signed activity posting, physical Boxing and lost-input timeout remain distinct from Guest Flow or source checks.

**Live changed on December 31.** Derrick’s selected **`52814d32b`** / **`BvIAwMLJ`** first replaced the homepage with an additive switch, retaining stable **0.1.2** and exact prior root HTML as rollback. Later separately reviewed Webcam/hidden-label and Radio-retry updates reached Live **`577398238`** / **`vyNsy2sv`** at **8:58 PM ET**. Installed Guest passed **48/48**; Daily content stayed byte-identical. Thus stable 0.1.2 remains a retained release and rollback, **not the current homepage bundle**. Preserve previous assets and exact entry pages; the standard deleting/infrastructure-changing deploy script is not the procedure used for this release. The earlier repeated Expert audio errors remain unexplained despite passing paired controls. No new Live change is authorized here.

The January 1 Daily completed **20/20 ordered four-song workouts, 80/80 songs and 20 Results** at **5:35 AM ET** on **`424ab4a2`** / UI **`8a7e4be`**, entry **`CFs4rMSq`**, account 2, Chip slot 1, emulated headset. It gives no credit to newer Latest or physical Quest. All 80 `song_play` writes returned 201, not history readback. The publisher explicitly records the freeze lifted at **5:35 AM ET**; the next block starts **11:00 PM ET**. The new procedure requires a Pico `daily-done` marker after the explicit note, or after Coordinator confirmation if stopped early; the frozen record does not confirm that marker was touched. Do not infer hold release or batch admission from an estimated finish. Account 2 sessions were retired server-side at **11:15 PM ET on December 31**, with later sign-outs verified.

Four first-song Boxing package failures preceded successful responses without playback loss. The owner suspects canceled Preview preparation, not a confirmed retry; selector and browser-error logging were added for the next scheduled January 2 Daily. Wait for those logs before classifying the cause; no unscheduled workout or speculative repair. Keep internal-disk publisher builds and immediate preinstall checksum checks; the USB fault remains unproved repaired. Historical browser slots are not current claims. Sources: frozen publisher **`e27ea132`** and service **`d6b1a98c`**, January 1 cutoff **3:40 PM ET**. Proposed **0.1.13**, QA-only **0.1.12**, retained stable **0.1.2**, Demo, historical RC and current Live stay distinct. This documentation performed no deployment, recovery, browser or device action.

Coordinate the existing shared Spark browser slot before a test. The pipeline's `pause-until` and `hold-deploys-until` files separately pause tests and page changes for another owner's capture. Historical allocations do not establish a current hardware claim. Follow the [owning latest-pipeline plan](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/latest-pipeline/.plans/2026-12-11-latest-pipeline.md), not a new watcher or replacement publisher.

The December 11 approved lane-only API rollout uses 2048 MiB and preset 1.2.3; the table's older 1 GB value is historical. Recover the currently approved service/worker tuple with Backend2, not canonical main or a held knee/SDK candidate. The current paired rollout uses revision-checked code-only updates and retained rollback bytes; do not run the broad historical `ops/deploy.sh` example below over it. BeatSaver source audio now comes directly from its provider; see the [dated source-audio contract](../architecture/generated-chart-service-api.md#december-12-update-source-audio-and-bounded-cache-readiness).

## December 8: installed nightly readiness and operations alerts

The API owner records three installed outcomes on December 7: current/NEXT daily metadata **and actual package** reads, one priority-zero generation package followed by normal idle worker termination, and one narrowly gated internal email with a matching SES Delivery receipt. The first natural scheduled run on December 8 completed with zero failures; all eight current/NEXT metadata/package checks passed. This is bounded catalog progress, not whole-catalog regeneration or proof of every recipe.

Recover the existing once-nightly event at **07:30 UTC**, not a new timer or always-on Spark worker. It checks the release-calendar current and NEXT dates; archive fallback and merely queued work do not count as ready. Its existing bounds allow at most eight submit calls per release-calendar night and 128 inspected references per invocation. Missing/legacy availability is checked using the existing fresh provider path; explicit unavailable, private, NSFW and tombstoned content remain excluded. Unknown/network failure is not permission to generate. A dry run must not write cache/state/reservations/queue/notifications or launch a worker.

Backend2 is the sole authorized API deployer after Coordinator approval. Use the exact installed paired service/worker recipe and the unchanged predeploy guard; do not replace them with canonical main or run a writing nightly as an email test. Internal alerts use only actual boolean `notify.opsNightly.email.enabled: true`, a fixed recipient and the existing provider/receipt path. Keep global email/SMS and unrelated queues unchanged. Both the API and private SES receipt receiver need the matching narrow patch. SES Delivery proves recipient-server acceptance, **not inbox placement**.

Morning operations must independently confirm the existing invocation and advancing `lastCheckedAt`; a dead scheduler cannot report its own missed run. Use the [owning nightly runbook](https://github.com/AeroBeat-Workouts/aerobeat-vendor-aws/blob/main/ops/NIGHTLY-BACKFILL-RUNBOOK.md) for exact read-only checks, target identity, bounds and separately approved recovery actions. Historical source-only instructions in that runbook are superseded by its dated installed results, not permission to redeploy or repeat a paid test.

## Terms used on this page

- **Game:** the static browser build of AeroBeat, served at <https://www.aerobeat-workouts.com>.
- **API:** the chart service at <https://api.aerobeat-workouts.com>. It serves generated charts, playlists, accounts and billing.
- **bsgen:** the AI chart generator. It runs only on GPU workers, never inside the API.
- **Worker:** a process that takes generation jobs from the shared queue, runs bsgen, checks the result and stores the charts.
- **Spark:** one of four home NVIDIA DGX Spark machines, `dgx-spark-a` to `dgx-spark-d` (spark-a to spark-d). They are shared with the DSH fleet's DeepSeek model.
- **Spark Center Coordinator:** the DSH agent session on `chip` that owns Spark GPU time. It grants GPU windows.
- **Backfill:** bulk, low-priority generation of charts for popular BeatSaver maps ahead of demand.
- **Lead (Task Lead):** a DSH agent session that owns one bounded area of work under the AeroBeat Coordinator.
- **AeroBeat Coordinator:** the DSH agent session (Pico) that assigns AeroBeat Leads.
- **Ops host:** `pico`, the DSH machine that holds the AWS CLI profile `aerobeat` and runs every deploy script below.

## What runs where

| Piece | Where it runs | Source repo | How it is deployed |
| :--- | :--- | :--- | :--- |
| Game (kept semver releases; see current [release state](release-process.md#current-release-state)) | S3 bucket `aerobeat-site-<account>` (private) behind CloudFront, comment `aerobeat-site` | `aerobeat-web-assembly` (build), `aerobeat-website` (hosting, legal pages) | Approved semver publisher and immutable artifact; the root `ops/deploy.sh` example below is historical, not the normal release command |
| Legal pages | Same bucket, `/legal/privacy/` and `/legal/terms/` | `aerobeat-website/legal/` | Same deploy, added on every run |
| Review pages (staging) | Same bucket, `/review/` | `aerobeat-web-assembly/design/` | `design/publish-review.sh`; the menu integration build uses `design/publish-integration.sh` on the `menu-integration` branch |
| API | AWS Lambda `aerobeat-api` (Node 22, arm64, 1 GB) behind HTTP API `aerobeat-api` and the custom domain `api.aerobeat-workouts.com`, us-east-1 | `aerobeat-vendor-aws` (AWS adapter), `aerobeat-bsgen-service` (product logic) | `aerobeat-vendor-aws/ops/deploy.sh` |
| Data | DynamoDB tables `aerobeat-catalog`, `aerobeat-queue`, `aerobeat-takedowns`, `aerobeat-usage`, `aerobeat-athletes`, `aerobeat-meta`, `aerobeat-activity` (on-demand billing) | `aerobeat-vendor-aws` | Created if missing by the API deploy |
| Charts | S3 bucket `aerobeat-charts-<account>` (private). `transient-audio/` expires after 1 day | `aerobeat-vendor-aws` | Created if missing by the API deploy |
| Secrets | Secrets Manager `aerobeat-admin-token`, `aerobeat-stripe` (live), `aerobeat-stripe-test`, `aerobeat-dev-accounts` | — | Admin token is created by the API deploy; the others were created by hand |
| AWS GPU workers | EC2 instances from launch template `aerobeat-worker` (g6.xlarge, then g5.xlarge, then g4dn.xlarge). They exist only while there is work | `aerobeat-vendor-aws/src/worker.js`, `src/launcher.js` | The API starts them. Code ships through `ops/publish-worker-code.sh` |
| Spark GPU workers | `~/aerobeat-worker` on spark-a to spark-d, up to 4 processes per Spark | Same worker code, copied by `ops/spark-backfill.sh` | Started by hand from pico, inside a granted window |
| Sign-in | Amazon Cognito user pool `aerobeat-athletes`, app client `aerobeat-game`. Hosted sign-in page on `aerobeat-workouts.auth.us-east-1.amazoncognito.com` | `aerobeat-vendor-cognito`, `aerobeat-web-vendor-cognito` | Configured by hand; the API reads the pool and client ids from its environment |
| Payments | Stripe, live mode, account Gambit Games LLC, product "AeroBeat Premium" ($5/month) | `aerobeat-vendor-stripe` | Stripe-hosted pages; signed webhooks arrive at the API |
| DNS and certificates | Route 53 zone `aerobeat-workouts.com`; ACM certificates for `www`, the bare domain and `api` | — | Created or reused by both deploy scripts |

Every AWS resource is named `aerobeat-*` and tagged `project=aerobeat`. The AWS account also hosts other sites. The agent credentials can change only AeroBeat resources (see `aerobeat-bsgen-service/docs/aws-access-setup.md`).

For the API contract, see [Generated chart service API](../architecture/generated-chart-service-api.md). For sign-in and payment, see [Account identity and entitlements](../architecture/account-identity-and-entitlements.md).

### Credentials you need before anything else

- **On pico:** the AWS CLI (at `~/.local/bin/aws`) with profile `aerobeat` in `~/.aws/credentials`. This is IAM user `aerobeat-agent`. Every command below runs with `AWS_PROFILE=aerobeat`.
- **On each Spark that runs workers:** profile `aerobeat-spark-worker` in `~/.aws/credentials`. This is a narrow IAM user that can only read and write the chart bucket and the `aerobeat-*` tables (policy `aerobeat-vendor-aws/ops/spark-worker-policy.json`).
- **SSH from pico** to `derrick@dgx-spark-a` … `dgx-spark-d` and to `cookie` (which holds the bsgen model weights).

If pico's AWS key is lost, only Derrick can make a new one. The steps are in `aerobeat-bsgen-service/docs/aws-access-setup.md`. Never paste the key into chat.

## Rebuild and republish the game

Recover a published semver release from its kept `/releases/<version>/` build or GitHub Release artifact. Do not rebuild today's `main` and assume it matches a published release. The release tuple pins the assembly and its sibling packages; follow the [release process](release-process.md) to reproduce a candidate and rerun its gates.

Publishing a release to `/review/latest/` is separate from promoting it to the public root. Stable promotion and rollback both need Derrick and the Coordinator's approval. Keep immutable releases unchanged.

### Legacy 0.0.x rebuild procedure

The older public game used the "friend game" build: a signed static snapshot of `aerobeat-web-assembly`. It is **not** the output of `npm run build-release`, which makes an unminified raw proof artifact. The following commands describe that historical path, not permission to deploy a new root build.

1. In `aerobeat-web-assembly` on `main`, with the sibling repos checked out at their pinned commits, run the repo checks:

    ```sh
    npm test
    npm run test:unit
    npm run test:release-pack-policy
    ```

2. Build and sign the game. Output goes to `dist-friend-game/` with a signature sidecar, `friend-game-bundle-manifest.json`:

    ```sh
    npm run build:friend-game
    npm run test:friend-game-static
    ```

3. Freeze the build. Past releases were copied to `.tmp/cpu-r<patch>-verified-<commit>`, for example `.tmp/cpu-r158-verified-4ac9ba3` for 0.0.158. These folders are git-ignored and exist only on pico.
4. Run the end-to-end checks against the frozen build, as described in the [verification standard](verification-standard.md).
5. Publish the frozen folder:

    ```sh
    cd aerobeat-website
    AWS_PROFILE=aerobeat ops/deploy.sh ../aerobeat-web-assembly/.tmp/<frozen-build-dir>
    ```

What the deploy does:

- uploads the build to the bucket root and adds `legal/`;
- caches hashed `assets/` for a year and revalidates everything else;
- leaves `/review/` alone;
- fixes content types for `.wasm`, `.task` and `.glb` files;
- invalidates the whole CloudFront cache (`/*`).

The script is idempotent. Rerunning it also recreates the bucket, certificate, distribution, redirect function and DNS records if any of them are missing.

As of 2026-12-02, semver release tooling is built. Use the [release process](release-process.md) for the current release state, candidate gates, staging and publishing commands. The legacy root-deploy command above is not the semver release command.

## Redeploy the API

Run from pico, in `aerobeat-vendor-aws`, with `aerobeat-bsgen-service` checked out next to it:

```sh
cd aerobeat-vendor-aws
npm install
AWS_PROFILE=aerobeat ops/deploy.sh
```

The script is idempotent. In order, it:

1. creates the chart bucket and its lifecycle rules if missing;
2. creates any missing DynamoDB tables;
3. creates the admin token secret if missing;
4. updates IAM role `aerobeat-api`;
5. bundles `src/lambda.js` with esbuild and updates Lambda `aerobeat-api` and its environment;
6. ensures the HTTP API, certificate, custom domain and DNS record;
7. publishes the worker code to S3 and updates the `aerobeat-worker` launch template;
8. runs the **post-deploy guard** (`ops/guard-scheduled-packages.mjs`). The guard checks that every song in every scheduled, approved or Derrick-pending playlist still serves its package. The deploy fails if any song does not.

**Do not change the converter identity casually.** The identity in `ops/converter-version` is part of the cache key of every stored chart. On 2026-12-01 at 14:00 ET, a deploy recomputed it from changed converter source, and every package returned 404. Since commit `891340c` the identity is pinned in that file, and the deploy only warns when the source drifts. Bump the pin only together with a reconversion of the catalog.

Two other values must match between the API and the workers: `STABLE_VERSION` (bsgen 1.5.3) and `STABLE_WEIGHTS` (the model weights hash). Both are defaults in `ops/deploy.sh`.

## Roll back a release

### Game

Choose the last known-good **kept** release, confirm its version and artifact, and get stable-promotion approval from Derrick and the Coordinator. From the assembly checkout, preview the operation without changing the site:

```sh
scripts/release/publish.sh promote-stable <previous-version>
```

Only after approval, apply it and verify the public version and journeys:

```sh
scripts/release/publish.sh promote-stable <previous-version> --apply --stable-approved
scripts/release/publish.sh verify-stable <previous-version> --apply
```

The script reads the kept `/releases/<previous-version>/` build and deploys it through the website owner. It does not overwrite the immutable release. A historical 0.0.x snapshot may be used only if its frozen folder still exists and its deployment is separately approved; do not assume pico's temporary folders survived a fleet loss.

See [Release process](release-process.md) for the release/stable distinction. Never rerun `release` over an existing published version to perform a rollback.

### API

There is no Lambda version history to switch to. The deploy updates the function code in place and does not publish Lambda versions. To roll back:

1. check out the last good commit of `aerobeat-vendor-aws` and `aerobeat-bsgen-service`;
2. rerun `AWS_PROFILE=aerobeat ops/deploy.sh`;
3. keep `ops/converter-version` unchanged unless the catalog was reconverted.

### Charts

The 2026-12-01 chart sweep saved the rows it changed in `aerobeat-vendor-aws/ops/chart-sweep-2026-12-01-rows.json` so they can be restored. There is no general restore script.

## Curation is stopped: preserve serving playlists

**December 3 direction supersedes all historical curator/reviewer restart instructions.** Do not recreate these Leads, resume old timers or refill a 30-day buffer after a fleet wipe. New company curation is discontinued; existing scheduled originals keep serving unchanged. Read the [adopted transition plan](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/main/.plans/2026-12-03-safe-harbor-execution.md) and final `~/.dsh/projects/aerobeat/.curator-work/RESUME.md` before any old runbook. The [qualified pitch](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/main/.plans/2026-12-03-safe-harbor-pitch.md) is a product direction, not a legal guarantee.

### Cold-start checks, not curation writes

1. Recover the Coordinator/API ownership and inspect the latest plans. Historical scripts in `aerobeat-vendor-aws/ops/curation/` are not current instructions to act.
2. Read `GET /v1/playlists/daily`. Authorized operators may inspect `GET /v1/admin/calendar` and `GET /v1/admin/playlists`; preserve existing rows, dates, checks and logs. The Curator's last verified snapshot was 61 original scheduled dates December 2–January 31, with 60 consecutive from December 3. A backend delivered batch of 20 is not the full calendar.
3. Keep `daily-2027-01-28-celebration` unapproved for publication (last `derrick_pending`) and `daily-2026-12-29-celebration-revision` unapproved for publication (last `submitted`). The January 28 Move Mix and December 29 scheduled original remain intact. Do not move, replace, submit, schedule, reject/recreate or replay old drafts. Reviewer passes and earlier approvals do not lift the stop.
4. Diagnose package failures with the API owner and `ops/guard-scheduled-packages.mjs`; preserve the converter pin and copyright restrictions. Daily fallback uses the oldest eligible released archive playlist, skipping tombstoned songs. If none exists, or daily is disabled, a 404 is possible; escalate an outage rather than curate a replacement.
5. Keep canceled shared song-store branches/flags off. Shared BeatSaver delivery and cross-athlete private-audio dedup were not deployed and must not be activated during recovery. Existing private My Music storage and ordinary application backups are separate.

No deletion, unscheduling or archive date is authorized. Any later archive is playlist metadata only to cookie's internal drive, with a small read-back check and explicit direction; no audio transfer. Do not delete the separate internal research corpus on this instruction.

The old watchdog may still report low buffers or stale pending reviews. Its exit codes are diagnostic, **not recovery acceptance or orders to catch up**. Do not rearm refill schedules. Replacement Home/free creation/Pro Boxing remain a separately approved transition, not a restart prerequisite. See [Playlists and curation](../architecture/playlists-and-curation.md) for source links and [How to start work](start-work.md#december-3-restart-boundary) for assignment boundaries.

## Generation backfill and Spark GPU windows

### How generation is routed

All workers, on AWS or on a Spark, take jobs from the same DynamoDB queue, `aerobeat-queue`. Each job has a lease. A crashed worker's job returns to the queue when its lease lapses.

- **Athlete requests** are queued at priority 1 or higher. The API starts an AWS GPU worker when work is queued and none is running (`WORKER_MIN_QUEUED=1`). That worker stops itself after 10 idle minutes and has a 6-hour hard stop.
- **Backfill** is queued at priority 0. The installed bounded nightly path now uses the compatible existing AWS worker at `MIN_PRIORITY=0`, preferring athlete priority-one work. It is no longer Spark-only. Match the actual worker/recipe closure in the [December 8 nightly section](#december-8-installed-nightly-readiness-and-operations-alerts); do not alter a running worker by assumption.

The Spark commands below describe the **older manual path**, not an automatic recovery action or a substitute for the installed bounded nightly. Historical GPU windows and session IDs must be reconfirmed with current owners before use.

### Who grants Spark time

The Sparks normally run the fleet's DeepSeek model. Any GPU use on a Spark stops DeepSeek for the whole fleet. So:

- Spark GPU time needs a window from the **Spark Center Coordinator**, a DSH session on `chip` (session `session-0c20067c` as of 2026-11-30; confirm with `peer_sessions` on chip).
- The agreed window is nightly, **00:00–06:00 ET** (Derrick, 2026-11-30).
- Do not touch a Spark GPU outside a granted window. A stray CUDA process blocks the Spark Center's stop check.

### Set up a Spark worker host

Run from a DSH host (pico, cookie, chip or byte), not from a Spark. The Sparks' own internet is slow, so everything is downloaded here and copied over.

```sh
cd aerobeat-bsgen-service
ops/setup-gpu-worker.sh derrick@dgx-spark-b        # installs into ~/aerobeat-worker
```

It installs, under `~/aerobeat-worker` on the Spark:

- `bsgen/`, a `gambit-bsgen` checkout with its native rules rebuilt for the Spark's CPU;
- `.venv/`, Python 3.12 with CUDA torch;
- `bin/` with static ffmpeg, and `node/` with Node 22;
- the bsgen weights, copied from this host's Hugging Face cache or from `WEIGHTS_FROM` (default `cookie`).

It is idempotent and touches no GPU. Set `GPU_CHECK=1` only inside a granted window to run a small GPU test.

Then put the narrow worker key on the Spark as profile `aerobeat-spark-worker` in `~/.aws/credentials`. Derrick created the IAM user `aerobeat-spark-worker`; a lost key needs him.

### Start, watch and stop a backfill night

Run from pico, inside a granted window. The script changes to the projects folder itself, so the `--ids` path is relative to `~/.dsh/projects/aerobeat`:

```sh
cd ~/.dsh/projects/aerobeat/aerobeat-vendor-aws
AWS_PROFILE=aerobeat ops/spark-backfill.sh start --ids aerobeat-vendor-aws/ops/backfill-ids.txt
ops/spark-backfill.sh status
ops/spark-backfill.sh stop
```

What `start` does:

1. with `--ids`, queues the next batch (default 1,300 maps) from the popularity-ordered list `ops/backfill-ids.txt` (23,539 BeatSaver maps, non-NSFW, 8 minutes or shorter, most upvoted first). Maps that already have charts are skipped;
2. copies the current service code to each Spark and installs its dependencies;
3. starts 4 worker processes per Spark under `setsid`, with `NO_SHUTDOWN=1` so a worker never powers off a Spark;
4. arms a hard stop at `--until` (default 05:40 ET, before the window ends).

Defaults: all four Sparks (`--hosts` to choose), 4 processes each (`--procs`). Logs are `~/aerobeat-worker/backfill-<n>.log` on each Spark. `stop` sends SIGTERM to every worker; a worker finishes or abandons its job, and an abandoned job returns to the queue when its lease lapses.

Measured capacity: 4 processes per Spark is the sweet spot, 1.72 times one process. Two Sparks scale nearly linearly. The top 2,000 maps take about 16 hours on one Spark (`aerobeat-bsgen-service/docs/stress-results.md`).

### Other generation scripts

- `aerobeat-vendor-aws/ops/sweep-charts.mjs [--requeue]` checks every stored chart for notes past the end of the audio. With `--requeue` it removes bad rows and queues them again at backfill priority.
- `aerobeat-bsgen-service/scripts/precompute.js` and `scripts/stress.js` are proof and load tools. They use local file stores, not the production queue. Do not use them to fill production.
- `aerobeat-bsgen-service/scripts/worker.js` is also a local-store worker. The production worker is `aerobeat-vendor-aws/src/worker.js`.

### AWS GPU worker image

The AWS worker boots from an AMI built with `aerobeat-vendor-aws/ops/provision-worker-host.sh`. Code fixes do not need a new image: `ops/publish-worker-code.sh` uploads source that the worker pulls at each boot. `ops/worker-template.sh <ami-id>` points the launch template at a new image. The API deploy runs both of the last two for you.

## Confirm recovery

Run these after any recovery. All of them use the real deployed services.

| Check | Command (from pico) | Healthy result |
| :--- | :--- | :--- |
| Game is up | `curl -sI https://www.aerobeat-workouts.com/` | `200`; open it and check the version shown matches the release |
| Bare domain redirects | `curl -sI https://aerobeat-workouts.com/` | `301` to `https://www.aerobeat-workouts.com/` |
| Legal pages | `curl -sI https://www.aerobeat-workouts.com/legal/privacy/` | `200` |
| API answers | `curl -s https://api.aerobeat-workouts.com/v1/playlists/daily` | `200` with today's playlist (the daily rolls over at 05:00 UTC) |
| Playlist songs serve | `cd aerobeat-vendor-aws && AWS_PROFILE=aerobeat node ops/guard-scheduled-packages.mjs` | Exit 0, `N/N playlist songs serve` |
| Curation state (read-only) | Authorized `GET /v1/admin/calendar` and `GET /v1/admin/playlists` | Existing originals unchanged; no refill or pending-candidate publication |
| Playlists and library | `ops/e2e-playlists.sh` | All `ok`; inspect mutation/cleanup scope before running |
| Historical curation hand-off | Do not run `ops/e2e-curation.sh` as fleet recovery | New curation is stopped; old watchdog thresholds are not acceptance gates |
| Sign-in and roles (Cognito) | `ops/e2e-roles.sh` | All `ok` |
| Athlete score and Capture Data | `ops/e2e-rating-capture.sh` | All `ok` |
| A playlist plays in the real game | `cd aerobeat-web-assembly && node scripts/e2e-playlist-review.mjs --playlist=<id>` | Final line `ORACLE playlist-review PASS` |
| Spark workers | `ops/spark-backfill.sh status` (during a window) | Worker count per Spark and recent log lines |

The `e2e-*.sh` scripts run against production with test accounts and clean up after themselves.

## Known gaps

As of 2026-12-01, these are not documented or not built in the sources:

- **Legacy snapshots may be lost.** Semver tooling now keeps immutable releases; confirm the chosen version actually exists before rollback. Older 0.0.x temporary snapshots are not a substitute for kept releases, and may be unavailable after pico's disk is lost.
- **The freeze step is undocumented.** Sources name the frozen folders but not the exact copy command or the full release check list for the current 0.0.x builds.
- **GitHub Releases are not wired.** `scripts/submit-release-to-github.js` writes a dry-run file with a hard-coded version `0.0.1`.
- **No API rollback switch.** Lambda versions and aliases are not used, so rollback is a redeploy of older code.
- **No Stripe check.** No script confirms that Stripe webhooks still reach the API. Stripe and Cognito settings themselves were made by hand and have no setup script.
- **The AWS worker AMI build is incomplete in source.** `provision-worker-host.sh` expects `ops/build-worker-ami.sh` to have copied the repos, but that script is not in the repo.
- **Historical curation scheduling is obsolete.** Do not recover a watchdog/refill timer or recreate Curator/Reviewer sessions. December 3 final direction and pending-record preservation above supersede older schedules and session logs.
- **Spark windows are arranged by hand.** The planned worker heartbeat item `aerobeat-workers`, which would let the API hold back AWS workers while Sparks are running, is not built. The API still uses `WORKER_MIN_QUEUED=1`.
- **Whole-catalog completion is not established.** The installed nightly now records bounded progress and the first natural run passed December 8, but that is not completion of all catalog songs or all recipes. Read its current state/identity and actual packages before claiming readiness; do not restart the historical manual batch.
- **Several READMEs are stale.** `aerobeat-bsgen-service/README.md` still says "Pre-AWS" and "46 cases" (the suite has 120 tests). `aerobeat-vendor-aws/README.md` still lists compute, the API front door and CloudFront under "Not yet".

## Sources

- aerobeat-bsgen-service/README.md
- aerobeat-bsgen-service/package.json
- aerobeat-bsgen-service/docs/aws-access-setup.md
- aerobeat-bsgen-service/docs/aws-seam.md
- aerobeat-bsgen-service/docs/stress-results.md
- aerobeat-bsgen-service/ops/setup-gpu-worker.sh
- aerobeat-bsgen-service/scripts/precompute.js
- aerobeat-bsgen-service/scripts/worker.js
- aerobeat-vendor-aws/README.md
- aerobeat-vendor-aws/src/worker.js
- aerobeat-vendor-aws/ops/deploy.sh
- aerobeat-vendor-aws/ops/converter-version
- aerobeat-vendor-aws/ops/guard-scheduled-packages.mjs
- aerobeat-vendor-aws/ops/spark-backfill.sh
- aerobeat-vendor-aws/ops/enqueue-backfill.mjs
- aerobeat-vendor-aws/ops/sweep-charts.mjs
- aerobeat-vendor-aws/ops/fix-chart-sweep.mjs
- aerobeat-vendor-aws/ops/publish-worker-code.sh
- aerobeat-vendor-aws/ops/worker-template.sh
- aerobeat-vendor-aws/ops/provision-worker-host.sh
- aerobeat-vendor-aws/ops/spark-worker-policy.json
- aerobeat-vendor-aws/ops/e2e-playlists.sh, e2e-curation.sh, e2e-roles.sh, e2e-rating-capture.sh
- aerobeat-vendor-aws/ops/curation/README.md
- aerobeat-vendor-aws/ops/curation/watchdog.mjs
- aerobeat-vendor-aws git log (commit 891340c, converter identity outage fix)
- aerobeat-vendor-cognito/README.md
- aerobeat-vendor-stripe/README.md
- aerobeat-website/README.md
- aerobeat-website/ops/deploy.sh
- aerobeat-web-assembly/README.md
- aerobeat-web-assembly/package.json
- aerobeat-web-assembly/scripts/build-release.js
- aerobeat-web-assembly/scripts/submit-release-to-github.js
- aerobeat-web-assembly/scripts/e2e-playlist-review.mjs
- aerobeat-web-assembly/design/publish-review.sh
- aerobeat-web-assembly/.plans/2026-12-01-release-process.md
- aerobeat-web-assembly/.plans/2026-11-30-map-format-webcam-vr-audit.md
- aerobeat-web-assembly/.plans/skill-draft-aerobeat-delivery.md
- aerobeat-web-assembly-menu-integration/design/publish-integration.sh
- gambit-bsgen/.plans/2026-11-28-aerobeat-bsgen-service-architecture.md
- gambit-bsgen/.plans/2026-11-30-aerobeat-spark-first-generation.md
- gambit-bsgen/.plans/2026-12-01-aerobeat-tiers-v2.md
