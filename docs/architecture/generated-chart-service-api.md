# Generated Chart Service API

The generative map service turns a song request into playable AeroBeat charts and
keeps a durable cache of everything it has generated. This document is the client
contract: routes, payloads, and the error codes an athlete's app can branch on.

The service is owned by `aerobeat-bsgen-service`. It does **not** own sign-in. It
consumes a trust decision from the existing identity system (Amazon Cognito), then keeps
its own athlete records: tier, roles, preferences and athlete rating.

The base API contract below was checked on December 1, 2026 (bsgen-service commit
`0b6c5a4`, aerobeat-web-api commit `3789129`). Dated updates distinguish later source,
operational and client evidence through January 1, 2027 **3:40 PM ET**. The handler in
`aerobeat-bsgen-service/src/api/handler.js` remains the source of truth when this page
and the code disagree.

**December 6 source-only update:** the approved guest/public-music changes are described in [Account entitlements](account-identity-and-entitlements.md#december-6-source-change-not-a-live-entitlement-assertion); they do not establish a current live rollout. Selected lane plans can successfully finish with `selectedMusicalProfile`, `laneChangesAvailable: false` and message `no lane changes available for this song`. This expected no-gap result is not `generation_failed`, positive choreography or permission to fall back silently. The client must display unavailability and disable that lane choice. The cold first stored result now uses the same metadata helper as warm reconversion; concurrent selections retain their own profiles while sharing one base generation job. Eight handler/cache regressions pass on source `7e83b27`; native choreography and installed deployment are separate checks. Invalid requests and genuine compute/conversion failures keep their existing taxonomy.

**December 4 addition:** the [Friends ghosts](#friends-ghosts) and
[account achievements](#account-achievements) sections below describe current source
contracts, not a claim that this source revision is deployed in production. Their dated
operator evidence is identified separately from game acceptance.

## January 1 — New Year Daily passed; retries and inventory remain separate

This update covers events after December 31 **3:40 PM ET** through January 1, 2027 **3:40 PM ET**. These are attributed owner records and read-only source counts, not fresh API, account, browser or gameplay checks by this docs pass.

### New Year, New You passed 20 of 90 workouts on one exact build

The service owner reports all **20 assigned workouts / 80 ordered song checks** passed without reruns from **12:00:49–5:35 AM ET** on `integration-CFs4rMSq.js`, Game `424ab4a2`, UI `8a7e4be`. All 20 Results screens were inspected: New Year, New You, four songs, **16:03**, scheduled order **`318f → 271dc → 7f35 → 6366`**. Each of five difficulties covered Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. Test account 2 used Chip slot 1 with IWER, an emulated headset, not physical Quest.

**No song may fail or skip.** This is **20/90 for January 1**, not a fully verified date. Each exact build independently requires **61 dates × 90 = 5,490 complete ordered four-song start-to-Results runs / 21,960 song checks**. Neither earlier builds nor later Latest inherit these results. See the [January 1 exact-build coverage](playlists-and-curation.md#january-1-new-year-daily-and-exact-build-coverage).

The service owner initially described a song 1 package retry in Easy, Hard, Expert and ExpertPlus Boxing. The publisher's **6:02 AM ET** log inspection found failed `318f` requests **1.69–2.05 seconds** before successful selected Boxing responses, with all 20 Boxing songs passed. A canceled Preview download is suspected, **not a confirmed retry or selected-package failure**: the older failure logs lack the selector and browser reason, and no retryable HTTP 503 was observed. Runner `d6b1a98` adds those fields for the next scheduled Daily; that investigation remains pending, with no fix or extra workout performed. The request failures remain recorded but earn no failed-song classification without that evidence. All **80 `song_play` writes returned HTTP 201**; saved account history was **not read back**. Accepted writes, completed playback and verified saved history remain separate. All account 2 sessions ended server-side on December 31 at **11:15 PM ET**; every later sign-out was verified.

### Actual completion and the new nightly handoff are distinct

The publisher's explicit **5:39 AM ET** Daily-done record confirms all 20 workouts / 80 songs passed and the freeze lifted at **5:35 AM ET**; the next block starts **11:00 PM ET**. This is actual hold-release evidence, not the earlier **5:40 AM ET** estimate. Its new nightly policy adds a live-site Guest check just after midnight, before the Latest run, and a Daily-done marker on Pico after the explicit completion note. The next conversion batch waits for that marker; if a run stops early, the marker waits for the Coordinator to say the run is over. The service record specifies this procedure but does not itself prove the marker was written. This documents owner policy, not scheduling or backend authority for this docs pass.

The separate live-site Guest check at **12:00 AM ET**, Game `577398238`, covered setup and the January 1 Daily tile on Home only: no song playback or sign-in. It adds no matrix or account-history credit to the Latest build above.

### Scheduled ledger growth is not selected-package or playback completion

The January 1 scheduled ledger passed at **4:40 AM ET**: **146,706 eligible = 27,697 ready bases + 118,854 remaining + 155 failed**. Remaining is **110,752 missing + 8,102 queued or running**; popular songs missing: **0**. **25,232 bases await 1.2.15 variants = 25,186 analyzed + 46 unresolved**. Ready and the same-target variant backlog each rose by **2,156** since December 31. Inventory proves neither selected-package completion, conversion order, publication nor playback. The December 13 and 17 holds remain unchanged. No new live-playback evidence closes the previously reported tempo-repair gaps for `5a7c`, `6f60` or `33321`.

Source attribution: frozen service plan January 1 section lines 5–29, SHA-256 `004e301e28af4ff32123df3f33dfca97639723a91e7845f01ca9e92fa115fa5e`; actual ledger line 1, timestamp **4:40:56 AM ET**, SHA-256 `4f61cb5fcb8b20611039a109b4c8274b159f944e2138e052aa539e431a24b69b`. Frozen publisher lines 81–83 and 93 supply the request investigation and explicit Daily-done note, SHA-256 `c0de764c2c64fc0748351d7451216a3c9f2ca932a13e855628ff431fcce67f2d`. The linked coverage section pins the separately counted JSON. These are owner evidence, not new deployments or product validation by this docs pass.

## December 31 — overnight Daily passed; ledger and repair evidence stay separate

This update covers events after December 30 **3:40 PM ET** through frozen December 31 **3:40 PM ET**. These are attributed owner records and read-only source counts, not fresh API, account, browser or gameplay checks by this docs pass.

### Countdown Party passed 20 of 90 workouts on one exact build

By **5:36 AM ET**, the service owner reports all **20 assigned workouts / 80 ordered song checks** passed without reruns on `integration-CdaAhEQP.js`, Game `f6494100a`, UI `fa5e2a09f`. All 20 Results screens were inspected: Countdown Party, four songs, **16:07**, scheduled order **`4e81 → 7b68 → 5d8d → 75f`**. Each of five difficulties covered Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. Test account 2 used Chip slot 1 with IWER, an emulated headset, not physical Quest.

**No song may fail or skip.** This is **20/90 for December 31**, not a fully verified date. Every exact build independently requires **61 dates × 90 = 5,490 complete ordered four-song start-to-Results runs / 21,960 song checks**. Neither earlier builds nor later Latest inherit these results. See the [December 31 exact-build coverage](playlists-and-curation.md#december-31-countdown-party-and-the-overnight-daily-schedule).

All **80 `song_play` writes returned HTTP 201**; saved account history was **not read back**. Accepted writes, completed playback and verified saved history remain separate. All account 2 sessions were ended server-side on December 30 at **11:16 PM ET**; every later sign-out was verified.

### Overnight schedule is owner policy, not estimated completion

The owner records approval to prepare nightly at **11:25 PM ET**, start only once the API serves the new date and expect completion around **5:40 AM ET**. The default `daily.releaseHourUtc` is **05:00 UTC**: midnight ET in standard time, **1:00 AM ET** during daylight saving. Before the change, sign-in checks must use the date then live; a December 30 check using the next date timed out, a runner mistake rather than a demonstrated Latest fault.

Installs, API deploys, live-song repairs and heavy Chip work wait for the explicit Daily-done note, not the estimated finish. This documents the source owner's operating policy; it grants this docs pass no scheduling, deployment, account or hardware authority. The service records server maintenance at **2:30 AM ET** overlapping this run without visible effect: **169 API checks from 2:16–3:15 AM ET returned HTTP 200**. That bounded observation is not uninterrupted-service or gameplay proof outside the inspected run.

### Ledger growth and repaired packages are not playback

The December 31 scheduled ledger passed at **4:40 AM ET**: **146,654 eligible = 25,541 ready bases + 120,958 remaining + 155 failed**. Remaining includes **7,766 queued or running**; popular songs missing: **0**. **23,076 bases await 1.2.15 variants, including 46 unresolved**. Ready and the same-target variant backlog each rose by **2,991** since December 30. Inventory proves neither selected-package completion, conversion order, publication nor playback. The December 13 and 17 holds remain unchanged.

Backend3 repaired the tempo of `5a7c` (January 13), `6f60` (January 14) and `33321` (January 31) on December 30. The owner reports the new packages serving, but **no live playback since repair**. Package delivery does not close those playback gaps or authorize more repairs.

Source attribution: frozen service plan, December 31 section lines 5–31, SHA-256 `4e6390f1e895cfb452c6c2c8d59e74af8df3b10ef72ea881e785bf21349af5cd`. The linked coverage section pins the separately counted JSON. These identify inspected owner artifacts, not deployments or product validation by this docs pass.

## December 30 — scheduled ledger repair verified; Party Prep passed on one build

This update covers events after December 29 **3:40 PM ET** through frozen December 30 **3:40 PM ET**. These are attributed owner records and read-only source counts, not fresh API, account, browser or gameplay checks by this docs pass.

### First scheduled success after the owned-copy fix

The service owner records the December 30 scheduled ledger job passing at **4:40 AM ET**, its first scheduled run since December 29's owned AWS-package-copy fix `e1b1fad`. This is the first actual timed proof of that fix, superseding the pending verification in the December 29 entry. It does not turn December 29's manual count-step rerun into a successful scheduled job.

**146,616 eligible = 22,550 ready bases + 123,911 remaining + 155 failed**. Remaining includes **10,759 queued or running**; no popular songs are missing. **20,085 bases await 1.2.15 variants, including 46 unresolved**. Ready and the same-target variant backlog each increased by **2,325** since December 29. These inventory counts prove neither selected-package completion, conversion order nor playback. The December 13 and 17 holds remain unchanged; no repair approval follows.

### Party Prep passed 20 of 90 workouts on one exact build

By **10:22 AM ET**, the owner reports all **20 assigned workouts / 80 ordered song checks** passed on `integration-Ch4GcN3m.js`, Game `eeafad5b5`, UI `fe59eb3`. All 20 Results screens were inspected: Party Prep, four songs, **15:58**, scheduled order **`5d1f → 3694 → 6d63 → 348`**. Each of five difficulties covered Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. Test account 2 used IWER, an emulated headset on Chip slot 1, not physical Quest. **No song may fail or skip.** This is **20/90 for December 30**, not a fully verified date. The exact build independently requires **61 dates × 90 = 5,490 complete ordered four-song start-to-Results runs / 21,960 song checks**. See the [December 30 exact-build coverage](playlists-and-curation.md#december-30-party-prep-and-first-scheduled-ledger-success-after-the-fix).

All **80 `song_play` writes returned HTTP 201**; saved account history was **not read back**. Accepted writes, completed playback and verified saved history remain separate. Easy Boxing, Mixed and Mixed 90° first failed before any song loaded: the runner waited for setup after the game restored saved headset calibration directly to Home. Fix `d7d88c8` accepts Home in VR without changing song checks. The failed attempts remain in Easy run `a` and earn no credit. All account 2 sessions were ended server-side at **4:09 AM ET**; every later sign-out was verified. The publisher's **10:25 AM ET** record confirms the Daily finished at **10:22 AM ET**; the earlier **10:30 AM ET** estimate is not the completion evidence.

### Later installed checks do not transfer playback or history credit

The prior pending signed webcam Boxing check completed on December 29 at **3:56 PM ET**: independent QA confirmed legible Good, Great and Miss, combo reset and verified sign-out on `BL5NeCJS` using a silent fixture. The **3:45 PM ET** attempt had paused before swings and earns no grade evidence. Physical Quest 2 Boxing remains owed after January 5. Separate installed recovery and hand-colour checks later passed **7/7** in emulated VR and camera layouts; these are not full Daily runs.

Later installed History, Billing and Bookmarks checks used their own builds and read-only account evidence. They do not read back the 80 Party Prep writes. Latest subsequently advanced beyond `Ch4GcN3m`: by December 30 **2:49 PM ET**, Game `fbb6a9afe` / UI `91dbfc872`, entry `D6S0ch0P`, was installed. Its **9/9** silent emulated-VR turn checks passed by **2:54 PM ET**, not physical Quest or a full Daily. The later calibration/Camera Menu Controls package `DODbb2dG` remained staged and held for supplemental evidence and separate approval at **3:28 PM ET**. The test-only `UsJce3YG` package must not be installed; its unit command stopped at **24/26**, with later groups unrun, not a green suite. None of these packages inherits Party Prep credit.

Source attribution: frozen service plan through December 30 **10:22 AM ET**, SHA-256 `8cc23f31fc3b296a9797ed4f1810003e033d5cbc13796c431b908ec08db7038d`; frozen publisher plan through **3:28 PM ET**, SHA-256 `c6d610256c3720e72b1c98c2ff3c462d7bd6bb68939f1714bb4cef0f0c94481a`. The linked coverage section pins the independently counted JSON. These identify inspected owner artifacts, not deployments or product validation by this docs pass.

## December 29 — scheduled count failed; one-build Daily playback passed

This update covers events after December 28 **3:40 PM ET** through frozen December 29 **3:40 PM ET**. These are attributed owner records and read-only source counts, not fresh API, account, browser or gameplay checks by this docs pass.

### Manual ledger repair is not a successful full scheduled run

The December 29 **4:00 AM ET** job failed at its count step because borrowed AWS packages had disappeared from a shared folder. Fix `e1b1fad` supplies an owned copy; the count step was rerun by hand. **The next scheduled run is the first full timed verification of this fix.** December 28's successful run remains historical, not evidence that December 29 succeeded automatically.

The actual local ledger is timestamped **5:09:07 AM ET**: **146,508 eligible = 20,225 ready bases + 126,128 remaining + 155 failed**, after one takedown from 146,509 catalog entries. Remaining is **113,045 missing + 13,083 queued or running**; no popular maps are missing. At **1.2.15**, **17,760 bases need regeneration = 17,714 analyzed + 46 unresolved**. Ready rose by **1,239** and the analyzed same-target backlog by **1,203** since December 28. These inventory counts are not selected-package completion, conversion-order proof or playback credit. The December 13 and 17 holds remain unchanged; no repair approval follows.

### Hero of Time passed 20 of 90 workouts on one exact build

The owner reports all **20 assigned workouts / 80 ordered song checks** passed on `integration-CsbG4KRA.js`, Game `31b8e2e68`, by **9:56 AM ET**. All 20 Results screens were inspected: Hero of Time, four songs, **15:49**, scheduled order **`c7b2 → 11d08 → e7c1 → 1bf76`**. Each of five difficulties covered Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. These used test account 2 and an emulated headset on Chip, not physical Quest. **No song may fail or skip.** This is **20/90 for December 29**, not a fully verified date. The build independently requires **61 dates × 90 = 5,490 complete ordered four-song start-to-Results runs / 21,960 song checks**. See the [December 29 exact-build coverage](playlists-and-curation.md#december-29-one-build-daily-playback-and-manually-repaired-ledger).

All **80 `song_play` writes returned HTTP 201**; saved account history was **not read back**. Accepted writes, complete playback and verified saved history remain separate. The first Easy attempt at **4:23 AM ET** failed all four workouts at song 1 because the runner expected the old song-length measurement. Runner fixes `92da710` and `6a63c07` follow the new length measurement and menu layout and allow cover-loading reads; other playback checks are unchanged. The failed attempt left four playlist starts and no song plays. It earns no credit and is retained separately from the passing coverage rows.

All account 2 sessions were ended server-side at **4:12 AM ET**, retiring December 28's unverified lost session. A second server sign-out at **4:22 AM ET** ended the moved-button check; every later sign-out was verified. **The explicit Daily owner completion and sign-out at 9:56 AM ET**, recorded by the publisher at **10:10 AM ET** with Chip slot 1 free, ends the Daily hold. The earlier **10:30 AM ET estimate is not clearance**. Account 3's separate **11:25 AM ET** transition-hold release does not establish the Daily end.

### Drive investigation and later client releases stay separate

At **12:19 PM ET**, the service owner reported a silent bad read of a build-tool file created December 28 at **9:31 PM ET**: a 16 KiB stretch in the in-memory copy was shifted, while the on-drive file was good and the kernel logged no error. This is distinct from December 28's morning drive drop. The USB path is suspected, not proven; an idle **0 bad reads / 5.7 GB** repeat does not clear it under build load. The publisher's **12:35 PM ET** follow-through reproduced Latest on internal storage: **355 staged files and six public checksums matched**, and cached/direct reads agreed for **7,455 files in 21 USB folders**. Future builds stay on internal storage. This bounds the inspected package comparison; it neither establishes the fault's cause nor adds playback credit.

Later installed workout-history and bookmark checks are not readback of these 80 Daily writes. By **3:28 PM ET**, Latest had advanced to Assembly `0c3fc1986`, UI `75b8974`, renderer `edd2f88`, entry `BL5NeCJS`; it inherits no Daily credit from `CsbG4KRA`. Signed Boxing had paused before grading and signed out at **11:25 AM ET**; Miss/Good/Great samples remained unverified. Its later booked check and the installed-change review were still pending at this cutoff, not completed results.

Source attribution: frozen service plan at local pin `917e58e668ff219d70c03dbb443bf9633664d679`, through December 29 **12:19 PM ET**, SHA-256 `f8020648b39356fad749a967cc1816f6032eed83028064ca8c75e07cb2249050`; actual local ledger SHA-256 `e13db43fc21ed70275594ad018d7a2fc64f7e00b8f3a2f3129f5623b146fd79a`; daily script SHA-256 `fe3a2b546f7f99160707f2bc4bddc934f63fd1e145ddea331919276adf98f44f`. Frozen publisher plan at local pin `d668cbf988edc9b19d4269d5b4446595f79d142f`, through **3:28 PM ET**, SHA-256 `4cff88edbaab30870b4f39ac3174b8c203adbf7cf0bc4492df5eee5c9b9902fa`. The linked coverage section pins the separately counted JSON. These identify inspected owner artifacts, not deployments or product validation by this docs pass.

## December 28 — full timed ledger passed; playback and timing remain bounded

This update covers events after December 27 **3:40 PM ET** through frozen December 28 **3:40 PM ET**. These are attributed owner records and read-only source counts, not fresh API, account, browser or gameplay checks by this docs pass.

### First successful full timed run after the repair

The December 28 **4:00 AM ET** ledger job completed automatically in **39 minutes**, the first successful full timed run since fix `d506a8b7`. This supersedes the pending verification in the December 27 entry, without relabeling that day's failed full run as successful. **146,391 eligible = 18,986 ready bases + 127,250 remaining + 155 failed**. Remaining includes **7,860 queued or running**; no popular maps are missing. **16,511 converted songs await variants at 1.2.15**. Ready increased by **2,154** and the same-target variant backlog by **1,308** since the repaired December 27 ledger. These inventory counts are not selected-package completion, conversion-order proof or playback credit. The December 13 and 17 holds remain unchanged; no repair approval follows.

### One exact build passed 20 of the date's 90 workouts

The owner reports Neon Coast Drive completed in scheduled order **`31ad → 22e1 → 48a7 → 127ae`**, four songs, **15:43**, with all 20 Results screens inspected by the **10:40 AM ET** checkpoint. All **20 assigned workouts / 80 ordered song checks** ran on `integration-Bf3EcSNb.js`, Game `55c8ef085`: Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on, at each of five difficulties. These used test account 2 and an emulated headset on Chip, not physical Quest. This is **20/90 for December 28**, not a fully verified date; the build's full requirement remains **5,490 runs / 21,960 checks across 61 dates**. See the [December 28 exact-build coverage](playlists-and-curation.md#december-28-one-build-daily-playback-and-successful-timed-ledger).

All **80 `song_play` writes returned HTTP 201**; saved account history was **not read back**. Playback, accepted writes and verified saved history remain separate. Later builds inherit no credit. The publisher's separate **2:41 PM ET** R5 checkpoint records simulated-VR song-two playback on `D3_r-I_k` / `j9AxCx1J` using a stand-in account API, not later signed Daily evidence, real-account readback or matrix credit.

**Drive and session caveats are separate from coverage.** Chip's USB work drive dropped at **6:14 AM ET** after a hub over-current fault, interrupting Normal Boxing. That workout was rerun in full, not credited from the interrupted attempt. Other sessions recovered the drive in software at **6:32 AM ET**; no new drive fault was logged through **10:40 AM ET**, but the cause is not fixed. Sign-out for the lost session could not be verified. A new sign-in/sign-out passed at **6:33 AM ET**, and later sign-outs were verified, but the app revokes only its own session: the lost session may remain unrevoked.

### Five repaired-song timing checks were measured, not heard

At the **12:03 PM ET** checkpoint, signed-out Guest Search → play → Results passed for **`97eb`, `184bb`, `491cb`, `26a66` and `96aa`** on `integration-CosVPlMQ.js`, Game `2858555d2`: Flow Expert, turns/knees off, Chip emulated headset. First and last note times matched Backend3 within **1 ms**. These are **5 of 207 repaired songs in one mode and difficulty**, not the Daily matrix or complete repair acceptance.

The decoded-audio loudness comparison passed **23/25 song parts within 10 ms**. The first part of `97eb` and last part of `96aa` remained ambiguous and missed the predeclared rule. A follow-up restricted to sounds above **5 kHz** placed both within 10 ms in every part; deliberately wrong timings failed both comparisons. **Sync was measured, not heard.** The spectral follow-up does not erase the original two ambiguous parts or establish listening/physical-device acceptance.

The five plain teal Results covers were a runner artifact: it blocked the read-only `POST /v1/charts/readiness` used for Search covers, not a demonstrated game defect. Guest runners now allow it; a separate `184bb` replay on `integration-CfBZcxfX.js`, journey `Y5biVl`, showed the actual cover. This is a bounded cover retest, not new Daily credit.

Source attribution: service local pin `14b41995d88c5a0bcf5596c9d0896ed764e9a53a`, through December 28 **12:03 PM ET**; plan SHA-256 `a4ced219a353c92a8c36ac26b68d0782af3f16f553e758931542ad7b070a2e06`. The linked coverage section pins the separately counted JSON. The frozen publisher plan's SHA-256 is `cd5c591f629b383793bf4e6c9a33abb35191c648d44797dba1ddb66147f3e2e4`; its separate R5 event is December 28 **2:41 PM ET**. These identify inspected owner artifacts, not new deployments or product validation by this docs pass.

## December 27 — repaired ledger is not a successful full scheduled run

This update covers events after December 26 **3:40 PM ET** through frozen December 27 **3:40 PM ET**. It attributes owner records and read-only artifacts, not fresh API, account, browser or gameplay checks by this docs pass.

### Scheduled failure, then second-half repair

The December 27 **4:00 AM ET** job refreshed the catalog, then failed at **4:36 AM ET** because it borrowed AWS libraries from the removed `.paired-014-recordings-aws` checkout. Fix `d506a8b7` gives `ops/spark-prebake/` its own package manifest and lockfile; a fresh checkout needs `npm ci` in that directory. The owner reports **10/10 tests passing** with `node --preserve-symlinks --test ops/spark-prebake/*.test.mjs`. Without the job's flag, two files still cannot resolve a linked package, a pre-existing limitation. This docs pass did not rerun that suite.

The repaired ledger is timestamped **7:33:55 AM ET** and combines the morning catalog with a rerun of the job's second half. After one takedown: **146,341 eligible = 16,832 ready bases + 129,354 remaining + 155 failed**. Remaining is **121,355 missing + 7,999 queued or running**; no popular maps are missing. Ready increased by **2,589** since December 26. At **1.2.15**, **15,203 bases need regeneration = 15,157 analyzed + 46 unresolved**, up **2,313** against the same target. The daily script still has no Spark B copy. **The full December 27 scheduled run failed; December 28 at 4:00 AM ET remains the first full timed verification of the repair.** These inventory counts prove neither selected-package completion, conversion order nor playback, and do not lift the December 13 or 17 holds or authorize repairs.

### All five difficulties passed assigned recipes, across four builds

The owner reports December 27 Grand Prix Sprint completed in scheduled order **`ae82 → 164b0 → 1abd3 → 3b190`**, four songs, **15:02**. All **20 assigned workouts / 80 ordered song checks** passed, with all 20 Results screens inspected. Each difficulty covered Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. Easy, Normal and Hard used Spark B; Expert and ExpertPlus used Chip, with test account 2 and emulated headsets, not physical Quest.

Latest changed between runs: `integration-DzUbiRsC.js` has **13 complete runs / 52 song checks**, `integration-ButtjGd2.js` **1/4**, `integration-CkWnUKbb.js` **4/16**, and `integration-DSpinjqI.js` **2/8**. These are **20 runs across four builds, not 20 on each**, and not the date's full 90-workout matrix. Each build retains its own **5,490-run / 21,960-check** requirement across 61 dates. See the [December 27 exact-build table](playlists-and-curation.md#december-27-repaired-ledger-and-four-build-daily-playback).

All **80 `song_play` writes were accepted with HTTP 201**, but saved account history was **not read back**. The first Expert Mixed 90° attempt stopped before play because the runner waited for calibration already restored by the game; runner fix `9fc09709` accepts either fresh calibration or restored Home. ExpertPlus Mixed was stopped three times before play at load 5.7, above the unchanged 5.6 limit, then passed after competing work paused. Stopped attempts are not playback passes or grounds to shrink the denominator.

### Late December 26 evidence and Guest phone limits

The December 26 Expert owner checkpoint now confirms all four Results screens inspected, including the previously recorded Flow journey `zD01UR`. The three newly counted Expert runs use `integration-tHogg2ub.js` (Boxing) and `integration-DuY9Xsfq.js` (both Mixed recipes). Mixed 90° first stalled before play at **4:16 PM ET**; its fresh-session retry passed, with no cause established. ExpertPlus later passed four workouts across `integration-4VYWsW8n.js` and `integration-1VxBbRDA.js`, two per build. Build guards stopped earlier Mixed launches before loading. Both difficulty batches accepted **16 `song_play` writes each at HTTP 201**, without history readback; sign-out was verified after successful workouts. These records do not add the earlier Flow run twice or erase stopped attempts.

At December 26 **7:37 PM ET**, Guest Flow Easy off/off reached Wild Ride Results in an **850×390 emulated phone** on `integration-B1vbviKj.js`, journey `5AI2w6`: four ordered songs, **15:44**, no page errors. It used a simulated webcam with two actual still frames, not a real phone or live camera feed, and earns **no Daily coverage credit**. The script blocked one `POST /v1/charts/readiness` write. Touch and Mouse remain menu-only; Webcam is required to start a phone workout. Earlier setup/checker stops are retained as limitations, not additional passes.

### Installed client checks do not close history or physical-device gaps

The publisher records Library Preview installed as `DC_yxHAU`, followed by chart picker `DhjxYE-5`; bounded installed checks covered Library/station controls and retained Expert+ with a mixed-turn workout. The December 27 `DzUbiRsC` Song Personal check showed synthetic Fever history (46,650 and four completions), **not real-account readback of the Daily writes above**. Later `CkWnUKbb` signed-screen rotation checks and short silent webcam/emulated-headset workouts likewise do not establish a real signed account or full Daily coverage.

Webcam changes were installed as `DSpinjqI` at **2:09 PM ET**, fresh calibration as `Bhv1KtFC` at **2:49 PM ET**, and `BjmESxMs` at **3:18 PM ET**, with four served files matching each owner checkpoint. None inherits prior-build playback credit. At the **3:30 PM ET** publisher checkpoint, the installed Pro check still held the Chip quiet window; fonts, saber and later Radio work remained queued, not newly installed. Existing Radio publication is not authority for those later changes or new curation.

Source attribution: service local pin `baf0f7ad3d8f5fbd070e3d15dfc4a9ca142041ad`, plan SHA-256 `94c77ca5ce4e8c71c48b93e4d24761aed8a8d832369f7261394a9e8a04e9fda3`; repaired ledger SHA-256 `acbecb9f0b9996d3c0742b4c4329a090ea236fb6b69b183b60b5bb4c3823b3f4`; daily script SHA-256 `ea1b6003e28599d17a104ec4002beeeb651c45e7929b1f1536aa59b0eb4b0edd`. Publisher local pin `2e2abe28403d352290eb8717b68fbd5ae9dace83`, plan SHA-256 `461813ebda70405b72ca5c9ea9035de2fcff216fbc5a32bf16953b80412f5f4b`, through December 27 **3:30 PM ET**. These identify inspected artifacts, not new deployments or product validation by this docs pass.

## December 26 — first copy-free ledger completed; live evidence stays build-specific

This update covers events after December 25 **3:40 PM ET** through frozen December 26 **3:40 PM ET**. It attributes owner records and read-only artifacts, not fresh API, account, browser or gameplay checks by this docs pass.

### Actual first scheduled run without the Spark B copy

The December 26 automatic routine finished at **4:39 AM ET**, exit 0. The owner explicitly identifies it as the first run without the Spark B copy. The inspected daily script ends after local reconciliation, with no copy command, and the actual local ledger is timestamped **4:39:08 AM ET**. This is a completed outcome, not just December 25's plan; existing Spark B files were left alone.

The run read **1,493 pages / 146,280 maps**. After one takedown: **146,279 eligible = 14,243 ready bases + 131,881 remaining + 155 failed**. Remaining comprises **121,293 missing + 10,588 queued or running**. Ready rose by **1,697** since December 25; no popular maps were missing. At **1.2.15**, **12,890 bases need regeneration = 12,844 analyzed + 46 unresolved**, up **748** against the same target. These counts prove neither conversion order, current selected packages nor playback; no repair approval follows.

### December 26 live playback is not verified saved history

Wild Ride completed in scheduled order **`195f → 10377 → affa → 4e6f`**. The owner reports all 12 Easy, Normal and Hard Results screens inspected: four songs, **15:44**, test account 2 with IWER on Cookie, not a physical Quest. Easy ran **4:01–5:09 AM ET** across two builds; Normal ran **5:15–6:22 AM ET** on `integration-DMTsAWj4.js`; Hard ran **6:44–7:51 AM ET** on `integration-DCFUh1-K.js`. Each difficulty covered Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. Only Normal and Hard each have all four recipes on one exact build.

The current coverage JSON additionally records Expert Flow off/off on `integration-DCFUh1-K.js`, journey `zD01UR`, **9:51–10:07 AM ET**. Its inspected journey records four ordered completed tracks, normal speed and the Results route without an error. This is one extra complete run, not all four Expert recipes or an owner claim that every Expert Results screen was reviewed. The [December 26 coverage table](playlists-and-curation.md#december-26-copy-free-ledger-and-current-date-playback) keeps all three tested builds separate from older history and the full matrix.

The owner records **48 accepted `song_play` writes (HTTP 201)** for Easy, Normal and Hard. Saved account history was **not read back**. App and hosted sign-out were verified for those sessions. No Expert write, playlist-write or pick totals are inferred. Accepted writes, completed playback and verified saved history remain separate claims; none validates a later Latest build.

### Client publication advanced, not the playback matrix

The publisher's December 25 **3:46 PM ET** installed arrow retest passed over loaded artwork, resolving the prior phone failure. At **4:13 PM ET**, the installed long-description check reached the final line and returned through Close. These checks do not prove account persistence or full-song playback.

Radio is no longer merely a held candidate: the owner records Derrick's explicit publication decision at December 25 **4:26 PM ET**, installation at **7:00 PM ET** as Assembly `c05eebf8` / UI `0918c461`, bundle `BMOXox38`, and completed publishing checks by **7:09 PM ET**. Served hashes, Guest and short silent emulated Flow passed. Guest phone taps retained the Premium lock and Recent selection; the Pro pool 3 authentication, athlete and station-list reads returned HTTP 200 for a paid non-admin with 16 distinct stations. **Signed Pro browser Preview, stats and badges were not verified on Latest; no live Radio media or physical-headset playback was proved.**

Later station history `85a61e2b` includes Radio in Recent; the exact staged silent check retained one station before and after reload with repaired fixture durations. This supersedes the earlier Radio exclusion, not a real-account installed readback. Subsequent countdown, warm-up and cover-cache installations likewise do not inherit daily credit. At the **3:32 PM ET** publisher checkpoint, Preview was restacked and building, **not installed**; latest installed cover-cache bundle `tHogg2ub` had matched served hashes, Guest, short emulated Flow and visible Library → Search → Library covers. Visible art is not a cache hit-rate measurement.

Source attribution: service local pin `bb4d5d45ee295e3d3fd8ee3aa58cabd635be9216`, prebake plan SHA-256 `89b64228ac82e9295e87a78e877ab72990ba24f756b3b91332c4a5b8203bea24`; actual ledger SHA-256 `10df43dce350ca3bb4098695ed4f303c5e104e1e28747bc17b335b7658ccfcd5`; daily script SHA-256 `ea1b6003e28599d17a104ec4002beeeb651c45e7929b1f1536aa59b0eb4b0edd`. Publisher local pin `84f7b83353d92a4ec996c285bf0b7997860f194d`, plan SHA-256 `60a5fb15b098894b0266b361b84c6de418b8d56ef2abe81e10520ad6a0026062`, through December 26 **3:32 PM ET**. These identify inspected sources, not public citations or new deployments by this docs pass.

## December 25 — reporting switched; playback is not saved-history readback

This update covers events after December 24 **3:40 PM ET** through December 25 **3:40 PM ET**. These are attributed owner records and read-only source counts, not fresh API, account, browser or gameplay checks by this docs pass.

### Actual 1.2.15 ledger outcome

The December 25 automatic run finished at **4:38 AM ET**, exit 0, after reading **1,492 pages / 146,210 maps**. After one takedown: **146,209 eligible = 12,546 ready bases + 133,508 remaining + 155 failed**. Remaining comprises **121,222 missing + 12,286 queued or running**. Ready bases rose by **1,692** since December 24; no popular maps were missing. A ready base is not complete selected-chart coverage or playback credit.

The owner explicitly records this as the **first completed count against variant version 1.2.15**: **12,142 bases need regeneration = 12,094 analyzed + 48 unresolved**. The inspected ledger source uses `reportedVariantVersion = '1.2.15'`. This is an observed reporting switch, not merely the prior plan. December 24's **10,325** used **1.2.8**, so the backlog totals are not comparable. No fresh outstanding-selection total, conversion-order proof or repair approval follows. Do not feed the pending list to catch-up conversion without a separate owner decision.

The Spark B copy was removed from the daily script at `5f066f6`; its first scheduled run without that copy is December 26 **4:00 AM ET**, still future at this cutoff. Existing Spark B files were left alone. This source change is not proof that a copy-free run has completed.

### December 25 live playback and accepted writes

Christmas Morning completed in scheduled order **`11d65 → 3e7b7 → 74e1 → 11d4d`**, with all 12 Results screens inspected: four songs, **15:16**. The owner reports four Easy recipes at **4:01–5:08 AM ET**, four Normal at **7:36–11:30 AM ET**, and four Hard at **11:49 AM–1:51 PM ET**. Each difficulty covered Flow, Boxing and Mixed with turns/knees off, plus Mixed 90° with knees on. Latest changed between runs: **eight exact builds**, with no one build covering all four recipes at any difficulty. The [December 25 coverage table](playlists-and-curation.md#december-25-reporting-switch-and-eight-separate-live-builds) preserves their separate denominators.

All **48 `song_play` writes returned HTTP 201**; the Easy batch also records **eight `playlist_play` writes at HTTP 201** and **12 picks at HTTP 200 `done`**, uncounted, with no conversion. The account history was **not read back**. Do not infer Normal/Hard playlist-write or pick totals from the Easy batch. App and hosted sign-out were verified. These used test account 2 and IWER, an emulated headset on Cookie, not physical Quest. Accepted writes are not verified saved history, and earlier runs do not validate newer Latest builds.

### Installed client follow-ups remain bounded

The publisher records webcam Flow installed December 24 at **3:43 PM ET** as Game `b0291bb5`, all four served hashes matched and installed Guest passed. Four staged synthetic workouts were still playing at 75–76 seconds; these are not natural full-song completions. Separate VR Flow `59283e7f` was installed at **4:31 PM ET**, with Guest passing at **4:54 PM ET**; VR punch `972efca4` was served at **5:13 PM ET**, with Guest passing by **6:12 PM ET**. These checks do not add daily coverage, physical timing or saved-history credit.

The December 25 publisher record confirms the Recent server prerequisite live, followed by client Game `0bea7eb4` / `integration-DCO3_CNc.js` installed at **6:25 AM ET**. Installed synthetic signed-in desktop **4/4** and emulated VR **8/8** checks passed; the later logged Guest reruns passed **8/8**, with empty history and no recurrence of the intermittent texture error. This supersedes the prior pending prerequisite, not proof of a real signed account's standalone-song history or a confirmed texture fix. Radio remains a **candidate, not a publication**: the inspected records supply no completed real-server loop and explicit “publish Radio” outcome. Its publication hold remains.

Source attribution: service prebake plan at local pin `cb448994b143e705a28fb545339280556d94896d`, through December 25 **1:51 PM ET** (SHA-256 `b17e561338cc926cde83bd87d59d840a730cc1dfec1554e7ad5a39a8540bb2cb`); publisher plan at clean local pin `b5677750e5c6b0e05e9c817403d6737e6733e579`, through **3:39 PM ET** (SHA-256 `bf4cc38506a4ee124a0777238a2c4928998a1fc254ee57cb5f2f63a12bb979c4`). These are source attributions, not public citations or new deployments by this docs pass.

## December 24 — more ready bases; separate playback and history evidence

This update covers events after December 23 **3:48 PM ET** through December 24 **3:40 PM ET**, including in-window events recorded later. These are attributed owner observations, not fresh API, browser, account or gameplay checks by this docs pass.

### Daily ledger and corrected variant target

The December 24 automatic run finished at **4:38 AM ET**, exit 0, after reading **1,492 pages / 146,164 maps**. After one takedown: **146,163 eligible = 10,854 ready bases + 135,154 remaining + 155 failed**. Remaining comprises **121,176 missing + 13,978 queued or running**. Ready bases increased by **1,093** since December 23; no popular maps were missing. These are inventory counts, not complete selected-chart coverage, conversion-order proof or playback credit.

The reported heuristic **1.2.8** backlog is **10,325 bases: 10,277 analyzed + 48 unresolved**. That target is now outdated: the owner records Sparks A and C converting at **1.2.15**. Reporting switches to 1.2.15 starting with the December 25 **4:00 AM ET** routine; this is a reporting change, not a measured 1.2.15 backlog or authorization to repair published songs. No fresh outstanding-selection count is established. Do not feed this pending list to catch-up conversion without a separate owner decision.

### Complete playback and saved history are different checks

On December 24 **3:24–4:16 AM ET**, production Latest `integration-Cr6zZSV9.js` completed the December 24 daily in Boxing Easy off/off, Mixed Easy off/off and Mixed Easy 90° with knees on: **three ordered four-song runs / 12 song checks**. Results showed Night Before Christmas, four songs and **15:54**. All nine picks returned HTTP 200 `done`, uncounted, without conversion. Six playlist start/finish records returned HTTP 201, but the runner wrongly blocked all 12 `song_play` records because they lacked a playlist ID. This is completed playback, **not proof of per-song history**.

After the runner correction, Flow Easy off/off completed on newer Latest `integration-DW6_s4uD.js` at **6:03–6:20 AM ET**: **one ordered four-song run / four song checks**, with the same Results title and duration. All four `song_play` and both `playlist_play` records returned HTTP 201; three picks returned HTTP 200 `done`, uncounted, without conversion. The saved account history was **not read back**. App and hosted sign-out were verified for both live sessions. Both used IWER, an emulated headset, not a physical Quest. Earlier Boxing/Mixed credit does not carry to this newer build or later Latest releases.

The owner also completed local advance checks and part of a Normal batch; [December 24 coverage](playlists-and-curation.md#december-24-live-and-local-workouts-stay-build-specific) separates those offline results from live evidence and the unchanged **61 dates × 90 required runs**. No song may fail or skip; missing and held combinations remain required.

### Installed client observations do not close the service gaps

The publisher records Results improvements installed December 23 at **5:54 PM ET**. Synthetic camera/emulated-VR completion retained compressed 256-pixel cover art and returned Home; a December 24 installed emulated-VR check retained the same live texture for **9.43 seconds**. Stubbed activity and silent local input do not prove live saved history or full-song playback. Recent and BeatSaver difficulty choices installed December 23 at **7:08 PM ET**. Subsequent installed Pro checks showed all six returned history entries, an empty completion ring on unfinished Mr. Blue Sky and checks on five finished entries. Daily Sarajevo offered Medium, Hard and Expert, not Expert+. These bounded observations do not establish every history or selected-package case.

Latest Game continued changing through Winter at December 24 **1:39 PM ET** and webcam Boxing at **2:34 PM ET**. Served-file matching, installed Guest Home → Preview and short synthetic scoring checks do not transfer earlier daily playback credit. Webcam Flow remained queued in the **3:11 PM ET** publisher record. Recent's newer standalone-song change still awaited confirmation that server change `bpla8.1` was live; Radio remained held for its checks and explicit publication approval. No backend rollout or publication authority follows from this documentation update.

Source attribution: service prebake plan at local pin `6dba04b48846eb30ea7ba2d38d821e08fa0bae27`, through its December 24 **12:05 PM ET** checkpoint; publisher release plan at local pin `a6d194f7ce51961e5bb9ba92e3eb4211ab2e9cd6`, through **3:11 PM ET**. The December 23 **3:59 PM ET** restart and **4:04 PM ET** performance records excluded from the prior daily pass now fall inside this window. The future December 25 reporting switch is a recorded plan, not a completed event. These pins identify inspected owner records, not public citations or new deployments by this docs pass.

## December 23 — ledger recovered; one build-specific daily pass

This update covers owner records after December 22 **3:40 PM ET** through December 23 **3:48 PM ET**. These are attributed owner observations, not fresh API, browser, account or gameplay checks by this docs pass.

### Reconciled ledger, not complete selected-chart coverage

The automatic December 23 run finished at **4:38 AM ET**, including reconciliation and transfer to Spark B, without a manual retry. Its **4:37:57 AM ET** ledger reports 146,107 entries minus one takedown: **146,106 eligible = 9,761 ready bases + 136,190 remaining + 155 failed**. Remaining comprises **121,119 missing + 15,071 queued or running**. Heuristic **1.2.8** variant regeneration still needs **9,182 analyzed bases plus 50 unresolved bases**. This supersedes the December 21 verified counts and December 22 no-fresh-ledger state, not the distinction between a ready base and complete selections. No fresh outstanding-selection total, worker-ordering proof or playback credit follows from these counts.

### Installed cached-playback repair and its observed limits

The repair previously staged as Game `0a224bd2` (`integration-gdYLHAEc.js`) was installed December 22 at **3:46:34 PM ET**; the publisher matched the served HTML, bundle and metadata at **3:46:41 PM ET**. Guest Home → Preview followed. At **5:08 PM ET**, signed playback advanced from 0.011 to 6.459 seconds in 6.622 seconds without page errors or rate/service stops. Two guarded requests were unidentified, so this short check proves neither pick behavior, a transition nor a complete workout.

Separately, the publisher recorded one natural four-track daily completion on installed Game `e4ba33dd` on Spark D. Four song submissions and one playlist submission returned HTTP 201; the reopened Personal board and fresh read showed grade E, no Fever and one completion. Home totals also advanced. The checkpoint does not identify the complete selected combination or ordered map IDs, so this is bounded signed-playback and persistence evidence, not additional matrix credit or proof for later builds.

On December 23, Latest Game **`682f3348` / UI `4b3ee983`**, served as **`integration-CZrTh2pB.js`**, completed Ghost of Christmas on Spark D using IWER, an emulated headset: **`11cfe → 1744 → 1f25d → 76a8`**, Flow Easy, turns and knees off, normal speed. Visible Results showed all four songs and **15:39**. Slots 2–4 each recorded `activity pick POST blocked` at cached playback start; no skip or fatal pick occurred. This is **one complete run / four song checks on that build only**, not current-Latest or physical Quest acceptance. A separate Personal GET returned HTTP 200 and count 1, but blocked writes mean it does not establish score persistence.

At **3:03–3:10 PM ET**, newer Latest **Game `50e15cd6` / UI `412e74d1`**, `integration-DDtoUlSy.js`, completed only the Carol of the Bells single-song Flow Easy off/off trial: **756 samples through 234.041 of 234.105 seconds**, natural Results showing **3 minutes 54 seconds**. The subsequent Boxing Easy daily decoded its first song but recorded no playback samples or end events. The runner intercepted a selected slot-2 `1744` `/v1/picks` request and stopped; Mixed never started. **Both workouts remain untested.** `ERR_BLOCKED_BY_CLIENT` is not a server rejection, athlete failure or skip. The real service response and subsequent player behavior are unknown; no product fix is inferred. Selected requests remain outside the ordinary cached-activity exception.

### Later installed changes do not transfer playback credit

The publisher records the import-worker fix live on Game `dbb4eecc` at **1:44 PM ET**. Emulated VR with 201 stored packages crossed songs without page errors; worker memory peaked at **26.1 MB**, versus the supplier's **202.9 MB** baseline. Installed Guest passed, but neither this nor synthetic gameplay proves the cause or removal of a physical Quest stall. Game `50e15cd6` / UI `412e74d1` shipped about **2:26 PM ET**, with all four served files matched. Its desktop/emulated-VR board review used fixtures; installed Guest subsequently passed at **3:23 PM ET**, superseding the pending state at **3:16 PM ET**. Video-fill fix `8542l` shipped at **3:26 PM ET** as Game `ec01788a` / UI `9232a019`, with all four served files matched. Three source checks and independent staged-VR review passed: the playing video filled the panel without inner blue margins. This is not physical-headset proof. The single-song trial and interrupted Boxing attempt above remain tied to tested Game `50e15cd6`; neither they nor earlier daily results transfer playback credit to `ec01788a`.

See [December 23 coverage and advance-check limits](playlists-and-curation.md#december-23-one-latest-daily-pass-separate-from-rc-and-advance-checks). No song may fail or skip; every missing or held combination remains required, without pooling builds.

Source attribution: service prebake plan at local repository pin `22bf61c6e92e4aaaaece1b5454658e4888f99eee`, inspected through its December 23 **3:18 PM ET** setup amendment; publisher release plan at local pin `749f2187bfa23981aae73ea29817a9bc2a8f4fe0`, inspected through **3:16 PM ET**. The **3:23 PM ET** Guest pass and **3:26 PM ET** video release are separately attributed to the publisher plan's later-recorded December 23 afternoon update, now committed at `9e78fb584fbc121e71ba8a55144c23a9012f6015`, not the earlier `749f2187` pin. Its **3:59 PM ET** restart and **4:04 PM ET** performance records fall after the frozen cutoff and are excluded. These identify inspected owner records, not public citations or new deployments by this docs pass.

## December 22 — no fresh ledger; cached-playback repair not installed

This update covers owner records after December 21 **3:40 PM ET** through December 22 **3:40 PM ET**. Installed observations below are attributed to owners; this docs pass performed no live API, browser, account or gameplay checks.

### Scheduled ledger failed before reconciliation

The scheduled service exited 1 at **4:36:16 AM ET** before reconciliation or transfer to Spark B. Node could not resolve `@aerobeat/web-contracts`; the service dependency directory was absent. The reason it disappeared is unknown. The inventory's **146,070 records across 1,491 pages is not an eligible count**. December 21 remains the last verified ledger: **146,042 eligible = 9,726 ready bases + 136,164 remaining + 152 failed**, with remaining split into **121,061 missing + 15,103 queued or leased**. The retained variant backlog is **173,237 selections across 9,664 analyzed bases, plus 62 unresolved bases**, not fresh December 22 progress. Recovery belongs to the service owner; no manual run or worker rollout is established.

### Cached playback: lookahead is not proof of a package miss

The owner's Pro single-song trial on Latest `integration-Dxq7riQf.js` reached visible Playlist Complete for Must be Christmas at **12:01 PM ET**, Flow Easy, turns and knees off, on Spark D with an emulated Quest 3. Both later December 22 four-song attempts stopped after 43 seconds without playback samples. Signed-in lookahead requested an ordinary `/v1/picks` operation alongside the next song's package GET, before its response. The runner blocked the request; no POST was sent. This is not evidence of a cache miss, conversion, athlete skip or completed workout. Backend storage checks found `117f9` base and Flow off/off packages for all five difficulties; signed delivery remained unverified.

The client repair must defer activity until cached playback actually starts. The runner still blocks every pick without fabricated responses. Only a matching deferred activity pick for the cached song that starts may continue with an explicit `activity pick POST blocked` annotation; lookahead, selected or unknown picks, misses, skips and incomplete playback remain failures. The owner requires a fresh single-song trial before another four-song attempt, after the repair is installed and a test slot assigned. The existing **39 complete RC runs / 156 song checks** are unchanged; [daily coverage and admin-preview limits](playlists-and-curation.md#december-22-ledger-unavailable-single-song-success-is-not-daily-credit) preserve all **5,490 runs / 21,960 checks** required across 61 dates.

### Installed artwork observations do not validate the staged repair

The publisher's December 21 **11:13 PM ET** installed Home review records empty completion circles restored on hero and visible roulette covers without new clipping or distortion; the supplier separately reports 6/6 covers ready. This is bounded Guest Home artwork evidence, not signed-in history, every artwork surface or PNG fallback after decode failure. Server-only artwork processing and the 512-large-Daily/256-elsewhere contract remain unchanged.

At December 22 **1:16 PM ET**, the publisher verified installed Game `06b64673` (`integration-BPOMFIyl.js`), UI `efdc0303`, renderer `f1c9ad8b` and Demo `79957cc5` (`index-ClPyy0EJ.js`). Guest Game emulation and Demo flat/emulation Avatar checks passed, but Game flat reported saber-texture errors. Those editor/Home checks do not establish signed-in picks or gameplay. Live automation was subsequently paused during API throttling; the deploy worker remained stopped.

The cached-playback repair in Assembly `0a224bd2` (`integration-gdYLHAEc.js`) was **staged only**, over that installed tuple, with UI, renderer and Demo unchanged. The **3:27 PM ET** local Guest comparison reached empty Home on both builds but never Preview: daily/list requests failed with `net::ERR_FAILED`, without a visible HTTP status. It cannot rule out a Preview regression or prove signed-in behavior. An offline synthetic-catalog comparison began at **3:28 PM ET**; no result or new installation is established by this cutoff. Later handoffs remain separate, not installed fixes.

Source attribution: service `.plans/2026-12-10-beatsaver-spark-prebake.md` at local pin `fa4146ecd9c2dd73a7f6218e95d688ee019d7a8c` (December 22 **1:01 PM ET**); publisher `.plans/2026-12-11-shared-screens-release-candidate.md` at local pin `226a0584d3c2bc81e9873be14b5d2df92928e387` (December 22 **2:55 PM ET**) plus inspected working-tree entries through **3:36 PM ET**. These pins identify inspected sources, not public citations or additional deployments.

## December 21 — installed artwork follow-up; unchanged variant work

This update covers owner records after December 20 **3:40 PM ET** through December 21 **3:40 PM ET**. Installed checks are attributed to the publisher, not fresh API, browser or gameplay checks by this docs pass. The inspected service plans add no package-cache, selected-stance or cover-worker rollout in this window.

### Installed artwork: Home returns, full textures and Demo size

The successor publisher records installed Guest Aqua Home returns on Game `BWSufZTH`: **1,674/1,674** live texture/draw observations across six returns. Subsequent Game `DEo5S6EY` and Demo `S9patZZ2` Home checks retained the full 512×512 texture, with two flat and four stereo draws. Independent review found the full art above the title with controls and roulette preserved; Demo still used a smaller padded square at that checkpoint.

The December 21 **1:54 PM ET** checkpoint records installed Game `53bd717d` (`DElQF-pH`), Demo `7a1b3200` (`BbUXQwak`) and UI `3feb13d`. Review of four Home captures showed Demo artwork growing from about 250 to 360 displayed pixels, while Game stayed about 368, with aligned captions and no side tint. These are displayed sizes, not source-texture resolutions. The owner also verified delayed 256 and loaded 512 textures at a 555.54-pixel square with full texture coordinates across returns and rapid changes; Popular showed 20 unique covers and For You retained its cover with window redraw stalled in emulated XR.

At **2:20 PM ET**, installed Guest Home checks on Game `BKyZKd-e` and Demo `Chn1aW6I` passed; independent review found only build-badge changes in four captures, with artwork intact. This supersedes the earlier Demo size and Home-return gaps only to the extent observed. Delayed loading is not installed PNG fallback after decode failure. Full-catalog, all-screen, Results, physical Quest and formal golden acceptance remain unproven. Server-only processing and the 512-large-Daily/256-elsewhere contract below are unchanged; private 128 textures remain unserved.

Source attribution: successor publisher's `.plans/2026-12-11-shared-screens-release-candidate.md`, December 21 installed Home/artwork checkpoints through **2:20 PM ET**, inspected at local source pin `c6237a8575770716bad4eded96dc02edcd950360`. This pin is attribution, not a public citation or a new installation. Later frozen queue entries do not establish installed behavior.

### Scheduled ledger: 42 more missing maps, no conversion credit

The December 21 scheduled transfer to Spark B completed at **4:37:56 AM ET**. After one takedown, the owner reports **146,042 eligible = 9,726 ready bases + 136,164 remaining + 152 failed**. Remaining comprises **121,061 missing + 15,103 queued or leased**: 42 more missing maps than December 20, with ready, queued/leased and failed counts unchanged.

All ready bases still need heuristic **1.2.8** variant work. The **9,664 analyzed bases need 173,237 selections** (9,599 × 18 + 65 × 7), and **62 bases remain unresolved**. These unchanged counts are inventory, not conversion attempts, completed selections or playback. Only scheduled monitoring and history QA continue; no new worker runs or conversion authority is established. See [unchanged playback credit](playlists-and-curation.md#december-21-more-missing-maps-no-new-playback-credit).

Source: [December 21 scheduled ledger and unchanged variant totals](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/54a753ccea48014e80fefc646b9e0fde6a697f18/.plans/2026-12-10-beatsaver-spark-prebake.md).

## December 20 — server-only covers and a partially reduced variant backlog

This update covers owner records after December 19 **4:02 PM ET** through December 20 **3:40 PM ET**. Installed observations are attributed to the owners, not fresh API, browser or gameplay checks by this docs pass. The package-cache and selected-stance delivery records below have no newer installation in the inspected window.

### Server-only artwork: corrected installed routes, bounded proof

The December 19 **4:17 PM ET** direction requires AeroBeat-hosted artwork only: use 512-pixel KTX2 for the large Playlist of the Day image and 256 elsewhere. If decoding fails, use the returned server PNG, never a direct BeatSaver cover request. Generate 128-pixel KTX2 privately, but do not load or serve it. This is the required client behavior, not evidence that every screen complies. Menu reads still do not perform image conversion.

At December 20 **1:13 AM ET**, the service owner reports published Latest Game `8c683998` Guest Search returned 20/20 matching server 256 textures with normal readiness and made no external cover requests in either the normal or readiness-blocked run. Those captures show the playlist grid, not every individual song. Earlier normal-readiness success on `3324bee9+` did not cover fallback: its blocked-readiness run fetched 20 BeatSaver JPGs. At that checkpoint, Demo `0d94ec27` stopped external JPGs but its browser content security policy blocked four Daily PNGs (`56fc`, `75ba`, `1492`, `1f2a`). That policy failure and the pending corrected desktop capture are historical, superseded by the publisher's later record.

The publisher closed `uo8qp.1/.2` after reviewing corrected 1600×900 Guest captures: Game `bea6849e+` showed the full selected song tile and 20/20 matched Search covers, with 39 small and one large KTX2 HTTP 200 overall; Demo `0d94ec27` showed Hero Showdown with four PNG256 HTTP 200. Provider requests were metadata only, and independent review agreed. Later installed observations at **1:08 PM ET** show Demo Daily `b1d29f94` with both leading covers and Game `ctHec5EB` with hero/focus sharing 512 and four neighbors using 256. At **1:17 PM ET**, Game `743bd8ed` showed artwork on all eight fully visible Library cards after loading; at **1:32 PM ET**, Demo `B2Pk0PZR` Home hero/focus matched without blanks. These supersede the earlier route/capture gaps, not full-catalog, Results, VR or golden acceptance. Demo resolution and installed fallback remain unproven in the publisher record through **3:30 PM ET**; backend worker holds below remain separate.

Source: [successor publisher's corrected installed artwork and remaining limits](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/4190143f2daf77eb6c4677a09afaee7c3ee13089/.plans/2026-12-11-shared-screens-release-candidate.md).

### Private cover expansion is not a full catalog rollout

The December 19 **8:25 PM ET** published-ID snapshot reconciled **147,447 IDs**, one version each. Of 9,731 stored versions, 9,721 matched it; the other ten remain intact. The 137,726 missing versions include 35 explicitly flagged entries; an absent flag is not eligibility approval. This artwork snapshot is distinct from the eligible chart ledger below. Exact archive checks resolved 4,266 of 4,267 unversioned inputs; `32b4b` remains held. Five identified takedowns remain absent. Eligible `2eac6` gained a verified cover set; its installed PNG/256/512 bytes matched storage and its private 128 request returned 404.

By December 20 **1:13 AM ET**, private thumbnail additions reconciled **32,080 objects and 2,760 receipts**, with no differences. These are mixed artwork-object/receipt counts, not complete catalog sets, released songs or playback credit. The source worker creates missing PNG and 128/256/512 KTX2 siblings before chart generation, but production worker deployment remains held. The isolated musical/pipeline check improved to **19/22**, not a full-suite pass: three replay assertions still expose differing source-version versus archive-digest identity handling. No worker rollout or replay repair is established here.

Source: [dated cover scope, private reconciliation and Latest/Demo checks](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/896f6d843e1684e02dbf061afcdc039b85d356af/.plans/2026-12-18-cover-variants.md).

### Scheduled chart ledger recovered; variants remain incomplete

The December 20 scheduled routine exited 0 at **4:37:26 AM ET** after transferring and renaming the ledger on Spark B, without a manual retry or worker launch. The owner reports **146,000 eligible = 9,726 ready bases + 136,122 remaining + 152 failed**, after one takedown. Remaining comprises 121,019 missing and 15,103 queued or leased. All 9,726 bases still need heuristic **1.2.8** variant work, including 62 unresolved bases. Here “ready” describes bases, not complete selections or playable workouts.

The 9,664 analyzed bases need **173,237 selections**: 9,599 need all 18, while 65 need seven each (every Flow setting plus Boxing with turns off and knees on). This is 697 fewer known outstanding selections than December 18, not 697 conversion attempts or new gameplay passes. Monitoring/history QA remains the authorized next step, not conversion. See [unchanged Playlist of the Day credit](playlists-and-curation.md#december-20-ledger-recovery-without-new-playback-credit).

Source: [recovered schedule and partial variant counts](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/ba61788abbd779dbd3fdfe87fa7eb65e1a34c4a4/.plans/2026-12-10-beatsaver-spark-prebake.md).

## December 19 — artwork refresh, package misses and selected charts

This update covers service-owner records after December 18 **3:40 PM ET** through December 19 **4:02 PM ET**, pinned at service `afb7531`. These are attributed installed readbacks and dated checks, not fresh API or gameplay validation by this docs pass. Saved goals, lifetime totals, chart-origin, handles and leaderboard contracts below have no new delivery record in this window.

### Natural For You artwork refresh

At December 19 **2:47 PM ET**, the ordinary guest For You response included PNG fallback and all three `coverVariants` links for songs `120`, `121f`, `1a705` and `2005`; the workout mirrored opener `120`. All 12 asset GETs passed file-signature and dimension checks without a cache bust. This closes the pending natural-refresh observation below, not client texture rendering or performance acceptance. The verified private inventory remains 9,730 sets / 29,190 keys. `A7` still needs fallback because its version identity is unresolved. The integrated conversion worker remains off pending backlog/allowlist reconciliation, a new claim, Spark Center clearance and Derrick's GPU approval.

Source: [December 19 refresh and held worker](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/afb7531/.plans/2026-12-18-cover-variants.md).

### Package misses must not hide completed work

The owner records a follow-up installed December 18 at **8:03 PM ET**: guest `fffff/package` returned 404 with `Cache-Control: no-store` and no ETag. This prevents new negative-cache entries from hiding a subsequently completed package; it does not purge existing caches. Successful public packages retain mandatory revalidation with `public, no-cache`, a strong ETag and `Vary: Origin, Accept-Encoding`. Guest `b769` returned unchanged gzip bytes and an empty matching 304. Access checks still precede validators. Six health checks passed before and after; configuration, CDN, client, data and other routes were unchanged. Independent review checked the actual bundles, including 404/503 and unchanged private responses. This is not shared fresh CDN caching or a client timing result.

Source: [installed miss protection and conditional readbacks](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/b05af32/.plans/2026-12-18-package-cache.md).

### Latest selected stance packages, not a Live base rebuild

The December 18 **4:49 PM ET** direction narrowed conversion to CPU-only Latest Playlist of the Day songs for December 2–18: 68 distinct songs and 11 stance-capable selections each. Three songs (`66e6`, `567`, `238a`) lacked analyzed bases and remain follow-ups without new inputs. At **6:59 PM ET**, the owner records installation for the other 65 songs: 715 selected rows, 1,430 matching checksums and 3,575 scored levels verified through the deployed package reader. All 65 base charts remained unchanged. Served Live used base-package requests rather than Latest's selected path; no Live, future-date, full-catalog or GPU rebuild is claimed. Fresh review verified 390 Mixed and 325 Boxing bindings; the separate 244-song release remains held.

At **7:39 PM ET**, Latest Game `0da939dd+` completed Boss Battle's four songs in order in guest Flow Auto on Spark C CPU with an emulated Quest 2. Packages and ZIPs returned 200 and Results showed Playlist Complete with four rows and 2,100 points. This bounded playback check does **not** exercise stance changes, paid selections, physical-headset performance or uninterrupted audio. It does not transfer credit to the RC 0.1.10 [coverage checkpoint](playlists-and-curation.md#december-17-coverage-checkpoint).

Source: [selected-package scope, installed reconciliation and guest playback](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/e5874a4/.plans/2026-12-18-clarity-stance-review.md).

## December 18 — artwork, account progress and package revalidation

This update covers owner records through **3:40 PM ET**, pinned at service `3b56309`. Installed HTTP checks below are attributed to the service owner; this docs pass did not exercise the live API or game.

### Versioned artwork

Optional `coverVariants: {png, ktx256, ktx512}` provides a 256-pixel PNG and 256/512-pixel KTX2 files for exact stored song versions. Playlist songs and chart-readiness responses can include it; a playlist mirrors its first song's art. Retain existing `cover`/`coverLarge` and PNG fallback if compressed-texture decoding fails. The owner records installation at **8:07 AM ET** and **9,730 private sets / 29,190 pinned files**, including all 244 Daily song slots and 61 playlists. Private storage is not public release: serving checks released membership, exact stored-chart availability and takedowns; future, held and 1024-pixel requests return 404. The `A7` inventory remains not ready despite stored files because its version naming is unresolved.

The For You artwork attachment was installed at **9:04 AM ET**. It runs after song selection, uses only an exact matching version and does not change contents or order. Daily's four version pins were verified. For You still omitted art at the cutoff, pending its natural 24-hour metadata refresh on December 19; no cache-bust or rendered-client acceptance is claimed. The CPU cover pipeline and archive-selection repair have isolated local proof, but the integrated worker was **not installed or enabled**. Backlog, allowlist, machine-claim and GPU/Center approvals remain separate prerequisites.

Source: [artwork contracts, installed readbacks and held worker](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/3b56309/.plans/2026-12-18-cover-variants.md).

### Saved goals and lifetime totals

Signed-in `PUT /v1/me/prefs` accepts `{"goalDays":5}` with an integer from 1–7; an invalid value rejects the whole update with 400. It returns updated preferences and preserves unrelated preferences. `GET /v1/me` exposes `prefs.goalDays` even without a time zone; optional zoned `progress.goalDays` is the saved value or null. `level` and `points` remain null. The owner records installation at **10:42 AM ET**, seven local HTTP checks and 42 bundled calls passing. Signed-in Latest save/reload remains a client-owner check, not established here.

`progress.lifetimeWorkoutMinutes` sums finite nonnegative reported `song_play.durationSec` divided by 60. `progress.lifetimeEstimatedCalories` independently sums finite nonnegative reported `calories` in kcal. Playlist summaries, captures and explicitly non-workout contexts are excluded; legacy song events without context can count. Null means unavailable, including a failed history read; zero is valid. Local-device estimates are not backfilled. The owner records installation at **10:51 AM ET** and eight local HTTP checks plus bundled checks, not naturally observed signed-in calorie ingestion or Home presentation.

Sources: [goal contract and installation](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/3b56309/.plans/2026-12-18-home-goal.md), [lifetime totals and limits](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/3b56309/.plans/2026-12-18-home-totals.md), and [API contract](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/3b56309/README.md).

### Public leaderboards and custom handles

The December 17 **7:03 PM ET** owner record reports global leaderboards installed. `GET /v1/leaderboards/{playlistId}?mode=flow&difficulty=auto&provider=aerobeat` returns up to ten `{rank,handle,points}` entries in `rows`, with shared ranks for ties. Boards distinguish mode (`flow`, `boxing`, `mixed`), difficulty (`auto` or 1–5) and provider (`aerobeat`, `beatsaver`); varying selections use comma-separated values in song order. Signed-in `GET /v1/me/leaderboard` returns `{enabled,eligible}`; `PUT` with `{"enabled":true}` requires adult eligibility and a handle. Opt-in defaults off, independently of Friends. Withdrawal hides the score; re-enabling requires a fresh completion.

A score needs a complete `playlist_play`: `completed:true`, `partial:false`, `completionId`, `durationSec`, `score.points` and `leaderboard:{mode,difficulty,provider,songs}`. Ordered songs identify IDs, integer points and resolved difficulty for Auto; song points must sum to the total. Only the best complete eligible score counts. Replay, marked server tests and discovery seeds are excluded. Synthetic bundled checks and installed guest read/preference-401 checks passed; an eligible signed-in client completion remains unverified and no public score was seeded.

Signed-in `PUT /v1/friends/me` accepts `{"handle":"Sky_7"}` after age entry: 3–16 ASCII letters, digits or underscores. Case-insensitive uniqueness is atomic; conflicts return `409 handle_taken`. Invalid, reserved, offensive or 30-day-cooldown requests return `400 invalid_request`; stale profile input requires reload (`input_stale`). Existing numbered public identities and reserved legacy bases are preserved. The owner records backend installation at **6:35 PM ET** and a corrected Latest signed-in test at **7:07 PM ET** covering visible conflict, a distinct successful choice, Home and sign-out. That flagged-test-account flow is not general game acceptance.

Sources: [leaderboard installation and open client check](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/3b56309/.plans/2026-12-17-global-leaderboard.md), [handle delivery and bounded signed-in check](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/3b56309/.plans/2026-12-17-custom-handles.md), and [route payloads](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/3b56309/README.md).

### Package revalidation, not an immutable CDN cache

The owner records the package-cache update installed at **1:35 PM ET**. Eligible public hexadecimal BeatSaver packages require revalidation; this is not immutable caching or a newly fresh shared CDN. Access checks run **before** validator handling or 304; private packages and errors are excluded. Responses vary on `Origin` and `Accept-Encoding`. The installed `860` check returned the unchanged 358,972-byte gzip package, a matching validator returned bodyless 304, and a stale validator returned 200. Health checks passed before and twice after installation. Configuration, DNS and CDN were unchanged; client load timing remains separate.

Source: [installed conditional-request checks](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/3b56309/.plans/2026-12-18-package-cache.md).

## December 17 — stored BeatSaver choices and service updates

These are dated service-owner delivery records, not fresh live checks by this docs pass.

### Search readiness and original charts

`POST /v1/charts/readiness` is a guest-accessible, read-only batch lookup: `{"maps":[{"mapId":"570","sourceVersionHash":"<full version hash>"}]}`. Send 1–50 BeatSaver IDs. It returns normalized lowercase pairs in input order with `ready` for the exact stored generated base. Invalid batches return 400; errors mean unknown, not a cache miss. The route respects takedowns and stored-object availability without contacting BeatSaver, recovering audio or generating charts. Generated readiness is separate from original-chart availability and does not prove audio or workout readiness.

The installed original-chart extension adds `beatsaverDifficulties` (Normal through ExpertPlus, levels 2–5) to readiness and accepts `charts=beatsaver&difficulty=4` on package GET for Expert, for example. It serves only an exact, previously converted and stored Standard chart. An unavailable level returns 404: there is **no generated fallback**, request-time conversion or device-side conversion. Omitting the option preserves generated-chart behavior. Choosing Difficulty must not silently change Chart. Audio still comes from the matching BeatSaver archive; the service does not store the song for this path.

The owner records the API installed at **1:12 PM ET**. The completed December 17 **6:40 PM ET** reconciliation accounts for all 9,621 inputs: **7,342 maps / 16,585 stored original levels**, excluding 2,194 screening cases, 42 extension-lighting cases and 43 validation failures (21 conversion, 20 intake, two difficulty mismatches). Independent QA reconciled every ID and all 7,342 stored hashes; guest `4a900` Expert matched storage and absent `3cf5` Hard returned 404. The final 14 versionless cases were matched against their ZIP/version/archive and passed 37 level checks before publication. No catalog metadata was edited. This serial CPU pass used neither GPU nor bsgen and does not prove full-catalog or playback acceptance.

Real Chroma and Noodle extension requirements remain excluded. Narrowly corrected metadata false positives do not add extension support. An installed Latest guest check started `570` Expert with the exact original chart; this is a start, not full-song, full-playlist or physical Quest acceptance. The earlier request-time conversion and labeled-fallback experiment is superseded and must not be described as the installed contract.

Source: [stored-chart API, final reconciliation and dated checks](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/3b56309/.plans/2026-12-17-chart-origin.md).

### Playlist artwork, metadata and account progress

- **Larger artwork:** optional `coverLarge: {webp, ktx2}` contains absolute HTTPS URLs alongside the existing thumbnail. The owner records a field-only update to all 61 originals and installed public readbacks preserving other data and order. Only exact linked artwork for a released playlist is served, with opener takedown checks: all 32 released files passed byte/CORS checks and all 90 future URLs returned 404. Stored future artwork is not early public availability. Only 46 originals were actually larger; this does not establish Home presentation quality.
- **Display metadata:** admin `PATCH /v1/admin/playlists/:id/songs/:provider/:mapId` accepts `title`, `artist` or both, trimmed to 1–200 characters, for a single matching song. It preserves identity, order, calendar and review evidence; identical values cause no write. Admin tier authorization remains required; an admin role alone is not enough. The owner records the separately approved December 23 slot-two artist correction to Trans-Siberian Orchestra. Do not repeat it.
- **Weekly progress:** `/v1/me?tz=<IANA time zone>` can include `progress.days`, seven Monday-first booleans for completed local workout dates this week, and `completedDays`. At that checkpoint unknown `goalDays`, `level` and `points` were null, not invented values. The December 18 saved-goal contract above supersedes the unknown-goal limitation. Invalid/missing time zone or a failed history read omits progress without losing identity. The scoped backend was installed December 16 at **9:17 PM ET**; signed-in Home presentation remains a separate client check.

**Client-source contract:** the web API SDK’s athlete refresh sends the browser’s IANA time zone when available and otherwise omits `tz`. Read optional `api.athlete.progress.days`; hide absent progress and omitted/null numbers, but retain valid zero values. Source commits `dd6ac4f`, `51c0322` and `9d803d1` establish that mapping, not installed Home acceptance. See the [SDK contract](https://github.com/AeroBeat-Workouts/aerobeat-web-api/blob/9d803d1/README.md#L31-L36).

Sources: [larger artwork delivery](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/800f7f2/.plans/2026-12-17-large-covers.md), [metadata endpoint and correction](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/800f7f2/.plans/2026-12-17-song-metadata.md), and [weekly-progress contract](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/800f7f2/.plans/archive/2026-12-16-home-progress.md).

## December 16 — playlist media and retryable package checks

These are service-owner records of installed changes and checks, not fresh live validation by this docs pass.

- **Optional playlist art:** public Daily, archive, detail and Popular objects carry `cover` when stored. The December 15 cover-only repair matched all 61 original calendar records, preserving songs and other metadata. Public readbacks passed; this does not prove rendered Library cards. Missing stored art was not proof that every card had appeared blank.
- **Optional song video:** playlist songs may carry `video`, a direct HTTPS MP4/WebM URL, not a YouTube ID. Draft and Create saves validate and preserve it; older clients may ignore it. The owner records final December 16 Daily/detail readbacks matching all four approved trial URLs in order. A Latest 0.1.4 emulated-Quest check sampled one muted Green Day video playing, 49–59 ms ahead of the song clock. That is not continuous synchronization, all-song Results or physical Quest acceptance. Trial removal still requires Derrick's finish signal; do not repeat the writes or remove values early.
- **Retryable package timeout:** a BeatSaver ZIP range-check timeout must not become a false `403 forbidden_tier`. Installed fix `53f590e` permits an already cached matching public package only with fresh explicitly safe metadata and a known available, explicitly safe catalog record. Otherwise that timeout returns retryable `503 compute_unavailable`. Explicit unavailability, safety blocks, takedowns and paid selections remain protected. The owner records installation December 16 at **10:34 AM ET**, a guest `133b` package HTTP 200, 13 source regressions and 10 mocked deployed-bundle checks passing. The accompanying AWS adapter distinguishes metadata and archive timeouts from explicit provider denials; metadata timeouts are retryable, not grounds for the safe-cache fallback. There was no installed timeout fault injection. The later complete four-song retest is recorded in the [coverage checkpoint](playlists-and-curation.md#december-17-coverage-checkpoint); client bounded retries remain a separate release concern.

The initial metadata backfill wrote **zero records**. Derrick later approved treating an omitted adult-content flag as safe **for that backfill only**, not package delivery. The authorized December 16 **8:12–8:14 PM ET** pass checked the same 41 targets, inserted and strongly verified only `860`, and skipped 40, including `133b`: their ZIP requests returned 200 rather than the required 206 with matching `Content-Range`. This completed the pass, not full cache coverage; do not retry or relax the remaining guards. Different recipe digests alone also do not prove regenerated charts or better gameplay. Source: [backfill decision and final result](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/edabdd0/.plans/2026-12-16-package-timeout.md).

Sources: [cover delivery](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/497aae6/.plans/archive/2026-12-15-playlist-covers.md), [video delivery and sampled playback](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/b6ecd14/.plans/2026-12-15-playlist-video.md), [timeout fix and limits](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/53f590e/.plans/2026-12-16-package-timeout.md), and [AWS timeout classification](https://github.com/AeroBeat-Workouts/aerobeat-vendor-aws/commit/acde62e).

## December 15 — public discovery and playlist descriptions

This dated update supersedes the older paid-only public-playlist guidance below. The service owner records the discovery rollout on December 15 and separately records description delivery and its draft-helper repair. These are attributed installed API results, not a fresh live check by this docs pass or Home/gameplay acceptance.

| Route | Current public contract |
| :--- | :--- |
| `GET /v1/playlists` | Guest/Free access to released public archive entries. |
| `GET /v1/playlists/:id` | Public released detail; unreleased records remain protected. |
| `GET /v1/playlists/popular` | `{window:"30d", playlists:[…]}`; released archive ranked by completed playlist plays descending, newest first on ties. Preview by playlist ID. |
| `GET /v1/playlists/mine` | Existing archive-based Recommended/Popular/New To You group; public, personalized only when signed in. Not the automatic workout composer. |
| `GET /v1/workouts/for-you` | `state:"ready"`, `basis:"taste"` or `"popular-fallback"`, and an unsaved `workout`. Preview its songs in order. `state:"insufficient_catalog"` has no workout to preview. Reads return `private, no-store`. |

Popular counts completed, nonpartial playlist plays, excludes explicit non-workout contexts, and deduplicates supplied completion IDs per athlete. Older finishes without context/IDs can still count. It is distinct from paid `GET /v1/stats/popular`, which reports distinct-athlete popularity. Marked synthetic discovery activity intentionally affects discovery ranking but is filtered from real community, admin and paid statistics. Installed guest and Free reads returned the same 14 ranked IDs; guest fallback and signed-in taste each returned four-song workouts. Fresh community totals excluded the fixtures. The December 16 **1:32 PM ET** owner check observed ordinary guest For You 200/ready with four songs. The naturally refreshed popularity aggregate's observed counts support exclusion of the marked fixtures. This closes the refresh observation, not the outstanding signed creator or authorized paid endpoint checks.

Public Daily, archive, detail and Popular playlist objects now carry optional plain-text `description` for Preview. Missing historical copy is allowed; removed cards omit it. The owner records a description-only transaction across 61 calendar records and matching Daily/14 archive/14 Popular/14 detail readbacks without changing song order or other fields. This metadata update proves neither new publication nor playback.

Curator draft saves preserve authored copy and otherwise derive text from the playlist title, song names and relative pace; private `themeNotes` never supply public copy. The first helper incorrectly compared the closing tempo with the opener and truncated multi-part names. Repair `860f03e` compares the last two named tracks and shortens only simple artist/title pairs. The owner records installation at **3:28 PM ET**, unchanged public responses/configuration, six focused and 44 isolated playlist checks passing, and a fresh independent review with no actionable findings. All 61 authored descriptions survived local resave. The first natural curator draft remains unverified; no live test draft was created.

Evidence: [discovery rollout](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/1218eb0/.plans/2026-12-15-discovery.md), handler change [85cb665](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/commit/85cb665), and [description rollout/repair](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/09dc5fa/.plans/2026-12-15-playlist-descriptions.md). Public music and ordinary Flow access do not grant private upload/audio access or paid variant selections. Daily playback progress and its still-open enforcement/history limits are recorded on [Playlists and curation](playlists-and-curation.md#december-17-coverage-checkpoint).

## December 12 decisions — processing, cache and catalog

Derrick set the following policy on December 12. These are architecture decisions, not a claim that every part is deployed:

- **Keep the front end lightweight.** All map and variant processing runs on the server. For each difficulty, the server makes 90°, 360° and Mixed mode variants and caches them with the song's charts.
- **Keep serving the cache.** Old maps and variants keep being served until a regenerated replacement is written or Derrick orders a cache-bust. Every package is tagged with its bsgen version and variant-heuristic version.
- **Regenerate only what changed.** Variants can be regenerated without regenerating base charts. A new base from a bsgen update always requires regenerating that song's variants with the latest variant logic. Once the repaired variant heuristic is ready, regenerate every existing variant first in the next free Spark queue, ahead of new song conversions; new conversions still include their variants. Keep serving each old variant until its replacement is written: this is regeneration, not a cache-bust.
- **Run the BeatSaver catalog on Sparks only, not AWS.** Process the popular list first, then the full catalog. Non-catalog Spark work has priority; the catalog fills idle time. Regenerating variants takes priority over generating new bases. A ledger tracks converted songs, variants pending, remaining songs and failures.
- **Design only:** duplicate-song detection for Create uploads and corpus deduplication are planned, not shipped. Backend2 (`e5a42381`) owns that plan.

The dated delivery evidence below does not override this policy or prove its full implementation.

## December 13 delivery — variant catch-up and proposed reuse

The catalog owner records the repaired variant writer live on idle Spark B/C since December 12, using heuristic **1.2.5** and exact analyzed bases. New base leases stopped before catch-up began. The four-song December 11 Daily readback checked eight selected outputs across forty difficulty entries; this is package evidence, not full playlist playback. By December 13 at **11:56 AM ET**, worker logs showed 8,214 distinct completed songs. The estimated 1,510 still pending included exceptions and 62 bases without analysis. Reconcile against a fresh ledger after drain; log totals alone do not prove all selectors are ready. Failed inputs stay held rather than being retried unchanged.

Create already reuses compatible byte-identical uploads by SHA-256. Recognition across encodings, uploads and separate BeatSaver IDs remains **design only**: the proposal checks the recording and its timeline, keeps ownership and source bindings separate, and falls back to ordinary conversion for uncertain matches. No acoustic index, corpus merge, deletion or automatic reuse rollout is claimed.

### December 14 — drained batches, reconciled ledger and zero-wait overflow

The assigned variant batches have drained. The December 14 recovered ledger reports **145,908 eligible songs: 9,724 converted, 136,032 remaining and 152 failed**. Of the converted songs, 9,162 have all eighteen current variant records; 562 remain pending, including 62 unresolved bases and 500 analyzed songs with 5,448 outstanding selections. These are reconciled metadata counts, not served-byte or athlete-playback acceptance. Failed and identity-mismatched songs remain held; there is no permission to retry them, lease new bases or force a refresh. The subsequent ordinary December 15 refresh completed at **4:38 AM ET**: the owner reports 145,932 eligible = 9,724 converted + 136,056 remaining + 152 failed. Against the newer heuristic target **1.2.8**, all 9,724 converted bases require regeneration (9,662 analyzed, 62 unresolved); the older 562-pending count is not comparable to this new target. At **12:11 PM ET**, four sleeping workers and no ready jobs were observed, not renewed catch-up throughput. The claim checker now admits only the approved shared Spark B catalog slot, not Blender C; marker eligibility alone proves no processing. The December 15 Daily API song order and bounded guest Home/Preview/playback checks are recorded in the [coverage checkpoint](playlists-and-curation.md#december-15-coverage-checkpoint), separately from metadata readiness. Source: [owner record](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/708e65a/.plans/2026-12-10-beatsaver-spark-prebake.md).

**December 18 scheduled recovery:** after the December 16–17 dependency failures, the ordinary **4:00 AM ET** run finished at **4:38:08 AM ET**, exit 0, with its ledger transferred and renamed on Spark B. The **4:38:04 AM ET** ledger reconciles 146,057 raw records minus one takedown: **146,056 eligible = 9,725 converted + 136,179 remaining + 152 failed**. Remaining comprises 121,073 missing and 15,106 queued/running. Popular-missing zero does not mean all songs are converted. Against heuristic **1.2.8**, all **9,725 bases** remain pending regeneration (9,663 analyzed, 62 unresolved). This closes scheduled ledger recovery, not variant catch-up, Latest playback or physical acceptance. At **1:05 PM ET**, system timers were active while session reminders remained usage-held; the Coordinator owns that recovery. The next routine is December 19 at **4:00 AM ET**; no manual rerun is authorized. Source: [recovered ledger and scheduled-run result](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/46c7fad/.plans/2026-12-10-beatsaver-spark-prebake.md).

Interactive public BeatSaver overflow is separate from the idle catalog. On December 13 the owner installed a dedicated public worker on Spark B and the AWS routing change at **zero wait**. The private minute recheck deployed successfully and recorded fourteen successful scheduled deliveries. Private jobs remain AWS-only; priority-zero catalog jobs remain off EC2. The proposed thirty-second Spark-first grace remains **off**. As of the December 14 at **1:25 PM ET** passive check, natural EC2 startup and a lone public job waking without a second request were still unproved. The AWS owner's December 16 record subsequently confirms a natural EC2 launch on December 15 at **6:33:59 PM ET**, not worker readiness, completed conversion or recovery of a lone public request without another POST. Do not mistake the 79 offline tests, launch or scheduled delivery for that end-to-end proof.

Create's cross-encoding reuse and storage/notification proposal remains design only, including the approved ability to repair takedowns using existing authorized items after downgrade and to finish already accepted jobs subject to rights and blocks. See the service's `2026-12-10-beatsaver-spark-prebake.md` and `2026-12-12-audio-reuse-and-overflow.md`, and the AWS adapter's active `2026-12-13-spark-first-overflow.md` and archived `2026-12-13-create-spark-architecture.md` plans.

## December 12 update — source audio and bounded cache readiness

The December 11 installed BeatSaver source-audio path returns derived charts with a manifest naming the verified Published version, download URL, archive SHA-256 and original audio entry/hash. The browser downloads the source ZIP directly from BeatSaver, verifies it and applies the recorded lead/gain once before native export. A Published version hash is not an archive or audio SHA-256. Both BeatSaver `/audio` forms return `422 audio_unavailable`; they do not sign historical stored audio. This supersedes the December 10 server-final-audio experiment, not Upload, My Music or YouTube behavior.

Legacy chart recovery uses the immutable raw manifest's original edits and analysis, not the final-audio manifest's zero edits. Existing raw/native/chart identities remain unchanged; changed delivery bytes receive a new content hash. Native export binds the actual browser-rendered audio hash. Historical stored media has not been deleted, and this contract grants no cleanup or bulk-backfill authority.

The owner records installed ordinary and paid-selected API/package checks. Later lane-only preset **1.2.3** is live, but proposed 1.2.4/knee annotations v5 and the SDK camera-chain correction remain separate held intakes. The saved December 11 four-song playlist is warm for Flow/OFF and Flow/90°, with twenty validated native difficulties in each recipe. Those are distinct cache keys/bundle hashes even when package IDs share a family. Cache readiness is not natural four-song playback or cold-generation acceptance; a later human cold-song failure remains under diagnosis. Do not substitute another day's Daily playlist.

The camera-chain correction filters impossible same-hand chains **after** camera hand remapping. Its packaged SDK checks pass, but Root intake and actual Webcam/Auto playback remain pending. Optional backend raw-chain filtering did not change the seventy recovered source charts and is not required for that client fix. See the service owner's source-audio rollout and paired-recordings plans; the rest of this page retains individually dated contracts.

## Internal nightly operations email — December 8

This is **not a public API endpoint**. Internal `createNotify().opsNightly({text})` uses a fixed operations recipient/subject and `ops-nightly` receipt tag; recipient, subject and tag overrides are rejected. Only actual boolean `notify.opsNightly.email.enabled: true`, through the existing admin settings route with a reason, enables this path. Default is off. Global email/SMS and copyright controls remain independent; enabling global delivery or draining historical mail is not part of nightly alerting.

The path reuses existing provider/suppression checks and durable notification receipts. It is internal nonmarketing mail, without the ordinary marketing footer or postal-setting requirement. `opsNightly` returns `notificationId`; internal `emailDelivery(notificationId)` reads its receipt/events. Queued/provider-accepted is not Delivery, and Delivery is recipient-server acceptance rather than guaranteed inbox placement. The API owner records a December 7 installed fixed-recipient test with a matching private SES Delivery event. This dated evidence does not authorize another send or establish ordinary athlete email/SMS delivery. See [nightly recovery](../operations/recovery-runbook.md#december-8-installed-nightly-readiness-and-operations-alerts).

### December 17 — actionable nightly summaries

The owner records the revised nightly formatter installed at **10:56 AM ET**, without changing configuration or alert triggers. It separates affected Daily dates from background queue findings and states the impact, backend owner and next action. `BROKEN` means a missing or invalid scheduled playlist; `AT RISK` means uncertain readiness, preparation needing attention or an interrupted check, not a confirmed failed workout. Default Daily checks do not cover every workout variant.

Technical diagnostics are escaped and folded under “Technical details” in supported HTML clients, with the full plain text retained at the bottom. The 15,125 findings in the reviewed example were distinct, unattempted Spark-only background jobs, not 15,125 athlete failures or a lifetime count. The owner directed that backlog be kept; no queue cleanup follows from the alert. Local rendered samples and bundled checks passed, but no live test email was sent and natural-alert mailbox rendering remains unverified. A later branded-mail rollout does not close that delivery gap. Source: [installed formatter and backlog classification](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/800f7f2/.plans/2026-12-17-nightly-rollout.md) and [summary meanings and local samples](https://github.com/AeroBeat-Workouts/aerobeat-vendor-aws/blob/153706c/.plans/2026-12-17-nightly-email.md).

## Where it runs

https://api.aerobeat-workouts.com (AWS us-east-1). The game at aerobeat-workouts.com
calls it directly; CORS allows that origin and localhost:5173 for development.

## What the game should do

1. **On the home screen**, show today's daily playlist from `GET /v1/playlists/daily`.
   It works for everyone, signed in or not.
2. **For paid athletes**, also show the personal library (`GET /v1/library`), the
   playlist archive (`GET /v1/playlists`) and the **For You** group
   (`GET /v1/playlists/mine`). Show guests and free athletes these as locked, with a
   Premium badge and a Subscribe button.
3. **When a paid athlete chooses a song** from search, call `POST /v1/picks`. Show
   "N new songs left today" from `GET /v1/picks/today`, and "Available tomorrow" at the
   cap.
4. **When a signed-in athlete starts a song from a playlist**, call `POST /v1/picks` with
   `via: "daily"` or `via: "playlist"`. This adds it to their library and does not count
   against the cap. Guests skip this step; they can download daily songs directly.
5. **Download charts** with `GET /v1/maps/:provider/:mapId/package`. The athlete must be
   entitled to the song (see [Package downloads](#get-v1mapsprovidermapidpackage)).
6. **Record activity** with `POST /v1/activity`: one `playlist_play` event when a
   playlist starts, one `song_play` event when a song finishes, and a second
   `playlist_play` (with `completed: true` and the total points) when a playlist finishes.
   Guests send nothing.
   A `song_play` with the v2 rating fields (`ratingKey`, `sections`) also updates the
   athlete rating and returns it (see [Athlete rating](#athlete-rating)).
7. **Show the athlete score** from `GET /v1/rating`. When a guest signs in, call
   `POST /v1/rating/claim` once with the ratings they built as a guest. Paid athletes
   can see a chart of it from `GET /v1/rating/history`.
8. **Upload Capture Data** (the recorded movement of a play) with `POST /v1/captures`,
   unless `GET /v1/me` says `capture: false`. The athlete can turn it off with
   `PUT /v1/me/prefs`.
9. **On a headset**, sign in with a device code (`POST /v1/auth/device`) instead of the
   hosted sign-in page (see [Device-code sign-in](#device-code-sign-in-headsets)).
10. **Before showing friends**, check `ageRequired` in `GET /v1/me`. If it is `true`, ask
    for the birth month and year (`PUT /v1/me/age`). The friends, notification and referral
    routes are under [Friends](#friends); the feature itself is described on
    [Friends and Social](friends-and-social.md).

Never hard-code caps or tier rules in the game. Read them from the API; every number is
a server setting.

## What the service stores

Converted charts, never songs. The server generates with bsgen, runs AeroBeat's own
converter (`aerobeat-web-content-authoring`, unchanged) on every difficulty, validates
the result, and stores a bundle: one Flow/Boxing authored package per difficulty plus
an audio manifest. Raw bsgen charts are kept too, so a converter change re-runs only
the conversion (about a second of CPU), never the GPU. The song is deleted after the
job. Decided by Derrick, 2026-11-29: server-side conversion is the standard for every
provider, so the client stays thin.

The client never parses Beat Saber files or runs the converter. Its steps:

1. Get the original audio. BeatSaver: download the map's archive (cross-origin
   allowed). Upload: the athlete has it. YouTube: `GET …/audio` from the service,
   kept at most 24 hours.
2. Check it against `audioManifest.verify` (exact SHA-256). A mismatch is
   `audio_mismatch` and must not be imported.
3. Replay `audioManifest.edits`: bsgen adds up to 2 s of silence and raises quiet songs,
   and every note is timed against that edited audio.
4. For each difficulty, set `song.audio = {filePath: songFilename, contentHash}`,
   re-validate, and export AEROPKG1. This is the format AeroBeat's runtime already loads.

`renderGeneratedSong` and `exportConvertedPackages` in `aerobeat-web-content-authoring`
do steps 2–4. The Vorbis encoder is `createFfmpegWasmVorbisEncoder` (ffmpeg.wasm with
libvorbis, about 31 MB, loaded only when edits are needed). On a real YouTube song it
builds all five packages in about 6 s, at 0 ms lag versus bsgen.

**Verified with no fakes (2026-11-29):** a YouTube song from the home-network mirror,
real bsgen on a Spark (68 s), real conversion (1.7 s), real Chromium assembly. All five
AEROPKG1 files pass AeroBeat's runtime parse and validation, and the assembled song
lines up with bsgen's at 0 ms lag at 5, 60 and 150 s.

### Bundle shape

```json
{
  "schema": "aerobeat/generated-converted-charts", "version": 1,
  "songFilename": "song.egg",
  "packages": [{ "difficulty": "Easy", "packageId": "…", "packageHash": "sha256:…", "package": { "…": "authored package, no song.audio" } }],
  "audioManifest": { "schema": "aerobeat/generated-audio-manifest", "version": 1, "verify": { "kind": "sha256", "sha256": "…" }, "edits": { "leadSeconds": 2, "gainDb": 5 }, "…": "…" },
  "rawChartsKey": "raw/…"
}
```

A song that has never been requested must be generated first, which takes longer. The
response tells you which case you got.

### Chart sanity

Since 2026-12-01, every bundle passes a **sanity check** before it is stored
(`src/domain/chart-sanity.js`). It catches two faults the Playlist Reviewer found:

- notes that run past the end of the audio, so the song can never finish;
- a difficulty or chart with no notes.

The audio end is the source duration plus bsgen's lead-in silence. If the last notes
overshoot it by at most 5 seconds, the service drops those notes and keeps the chart.
A larger overshoot means the whole chart is mistimed. That chart is refused with
`generation_failed` ("chart failed sanity: …") and is never stored. The same check runs
in the curation playlist check (see
[Admin: settings, curation and stats](#admin-settings-curation-and-stats)).

## Cache identity

Two requests return the same cached chart only when all of these match:

| Field | Meaning |
| :--- | :--- |
| `provider` | Which catalogue the map comes from (`beatsaver`, `youtube`, `upload`) |
| `mapId` | The provider's own identifier |
| `inputDigest` | Digest of the provider's archive |
| generator fingerprint | bsgen version, model weights hash, star ladder, seed, and generation options |
| converter fingerprint | AeroBeat converter version and profile |

The converter fingerprint is **pinned** in the deployment, not computed from the
converter source (`aerobeat-vendor-aws/ops/converter-version`, since 2026-12-01). An
unpinned deploy on 2026-12-01 recomputed it after a converter source change, every
stored chart's key stopped matching, and every package returned `404`. Now a source
change only prints a warning at deploy time. Bump the pin only together with a
reconversion of the stored charts. After each deploy, a guard checks that every song in
an approved or scheduled playlist still serves.

Identity is **per map**, not per song. Two mappers covering the same song are two
different charts and never collapse into one entry.

If a mapper replaces their upload under the same map id, the archive digest changes and
the stored charts no longer describe the file the provider serves. That situation is
reported as `input_stale` rather than silently regenerating, because the athlete asked
for a specific map and should know it changed.

## Routes

### `GET /v1/maps/:provider/:mapId`

Look up a cached chart. Never generates.

Query: `stars`, `bsgenVersion`, `weightsHash`, `seed`, `format` — the recipe fields.

| Status | Body |
| :--- | :--- |
| `200` | `{cache: "hit", chartKey, provider, mapId, stars, modes, bsgenVersion, packageSha256, createdAt}` |
| `404` | `{cache: "miss", provider, mapId}` — not an error; means no chart is cached yet |
| `409` | `input_stale` — cached charts exist but the provider's archive changed |
| `422` | `provider_payload`, `archive_invalid`, `unsupported_format`, `audio_unavailable` |

A cache miss is deliberately a plain `404` with `cache: "miss"` rather than an error
code. Asking "do you have this?" and hearing "no" is a normal answer, not a failure.

### `GET /v1/maps/:provider/:mapId/package`

Download the converted bundle (JSON, above). No song is included. Attach the athlete's
audio and export AEROPKG1 before import.

| Status | Body |
| :--- | :--- |
| `200` | Bundle JSON, `content-type: application/json`, `x-aerobeat-sha256` header (of the stored gzip) |
| `403` | `forbidden_tier` — the athlete is not entitled to this song |
| `404` | `provider_not_found` when nothing is cached for that map |
| `410` | `taken_down` |

The digest header lets a client verify the download without unzipping it first.

On the live API, any response body over about 4 MB is always sent gzip-compressed
(`content-encoding: gzip`), even when the client did not ask for it. AWS Lambda limits a
response to 6 MB, and large packages hit that limit before 2026-12-01. Browsers and HTTP
libraries decode this on their own; `curl` needs `--compressed`.

A download needs an **entitlement**. Any one of these is enough:

- the song is in today's daily playlist (anyone, including guests);
- the song is in the athlete's library (they picked it before, with `POST /v1/picks`);
- the athlete is paid and the song is in a released archive playlist;
- the athlete is an admin.

Otherwise the answer is `403 forbidden_tier`: pick the song first, or play it from a
playlist. Send the token when the athlete is signed in; without one, only today's daily
songs download.

### Signing in

Athletes sign in through AeroBeat's hosted sign-in page (email and password, or Google):
`https://aerobeat-workouts.auth.us-east-1.amazoncognito.com`, app client
`5muqonff85cduklpdd0941qftn`, authorization-code flow with PKCE, redirect
`https://www.aerobeat-workouts.com/auth/callback` (or `http://localhost:5173/auth/callback`
in development). Send the **ID token** as `Authorization: Bearer <token>`. The service
maps the sign-in to an AeroBeat athlete (created as `free` on first sign-in) and reads the
tier from its own athlete records (`aerobeat-athletes`), so tier changes apply on the next
request. In the game, use `aerobeat-web-api`, which handles all of this.

### Device-code sign-in (headsets)

A VR headset has no comfortable way to type an email and password. Instead the headset shows
a short code, and the athlete approves it on a phone or computer where they are already
signed in. This follows the OAuth device flow (RFC 8628). Added 2026-12-01.

1. **`POST /v1/auth/device`** (no sign-in, no body). Returns:

    ```json
    { "deviceCode": "…", "userCode": "BCDF-2345",
      "verificationUri": "https://www.aerobeat-workouts.com/link/",
      "verificationUriComplete": "https://www.aerobeat-workouts.com/link/?user_code=BCDF-2345",
      "expiresIn": 600, "interval": 5 }
    ```

    Show `userCode` and a QR code of `verificationUriComplete`. Keep `deviceCode` secret on
    the headset. The user code is 8 characters with no vowels and no 0/1/O/I.
2. **The athlete approves** on the `/link/` page, which calls
   **`POST /v1/auth/device/approve`** `{userCode}` with their normal sign-in token. Case,
   spaces and dashes in the code don't matter. Returns `{approved: true}`. An unknown,
   expired or already-used code is `400 invalid_request`. The admin token can't approve
   (`401`).
3. **The headset polls `POST /v1/auth/device/token`** `{deviceCode}` every `interval`
   seconds:

    | Status | Body |
    | :--- | :--- |
    | `400` | `authorization_pending` (retryable): not approved yet; keep polling |
    | `429` | `slow_down` (retryable): polling faster than every 4 s; add 5 s to the interval |
    | `400` | `expired_token`: the 10 minutes ran out; start again |
    | `200` | `{idToken, refreshToken, expiresIn: 86400}`. One use: the device code is then gone |

4. **Send `idToken` as `Authorization: Bearer <token>`** on every route, like a normal
   sign-in token. It lasts 24 hours.
5. **`POST /v1/auth/refresh`** `{refreshToken}` (no sign-in): returns a new
   `{idToken, refreshToken, expiresIn}`. A refresh token lasts 90 days. A bad or expired
   one is `401 unauthenticated`; sign in again.

These are **AeroBeat session tokens**, signed by the service itself rather than the
sign-in provider. They resolve to the same athlete record as the browser sign-in, so tier,
roles and preferences apply the same way. They are not stored on the server, so a single
token can't be revoked before it expires.

### `GET /v1/me`

The signed-in athlete. `401 unauthenticated` when not signed in.

```json
{ "athleteId": "…", "email": "…", "tier": "paid", "roles": ["dev"], "devMode": true,
  "prefs": { "captureOptOut": false }, "capture": true,
  "ageRequired": false, "friends": { "…": "own friends profile, see GET /v1/friends/me" } }
```

| Field | Meaning |
| :--- | :--- |
| `tier` | `free`, `paid` or `admin`: what the athlete may use |
| `roles` | Capability flags, separate from the tier: `admin`, `dev`. The `admin` tier always includes the `admin` role |
| `devMode` | `true` when `roles` has `admin` or `dev`. The game then shows its developer settings (for example hidden stats such as raw ratings) |
| `prefs` | Settings the athlete controls (see `PUT /v1/me/prefs`) |
| `capture` | Whether the game should record Capture Data. On for every signed-in athlete unless they opted out (decided by Derrick, 2026-12-01). Always `false` for the service's admin token |
| `email` | Present when the sign-in provider supplied one |
| `ageRequired` | `true` until the athlete has answered the age step (`PUT /v1/me/age`). Show that step before anything else |
| `friends` | The athlete's own friends profile once the age is set, otherwise `null` |

### `PUT /v1/me/prefs`

Signed in. Changes the athlete's own settings. Two settings exist, both booleans:
`captureOptOut` (stop recording Capture Data) and `regionOptOut` (never store the country
with plays, see [community totals](#get-v1community)):

```json
{ "captureOptOut": true, "regionOptOut": false }
```

Returns `200 {prefs}` with the settings that were changed. Unknown or missing settings
are `400 invalid_request`. Other stored settings are kept. The admin token cannot call
this route (`401`).

### `POST /v1/admin/athletes/:subject/tier`

Admin only. Body `{tier: "free" | "paid" | "admin", reason}`. `subject` is the AeroBeat
athlete id or the athlete's email. Use it to give testers paid access. Returns
`{subject, tier, by, reason, effective: "next request"}`.

### `POST /v1/admin/athletes/:subject/roles`

Admin only. Body `{roles: [...], reason}`, where each role is `admin` or `dev`. The
list replaces the athlete's roles; send `[]` to clear them. `subject` is the athlete id
or email. A `dev` role gives an athlete developer settings in the game (`devMode`)
without paid or admin access. Returns `{subject, roles, by, reason}`. Unknown athlete:
`404 provider_not_found`. Note that admin-route access is still decided by the
`admin` **tier**, not the `admin` role.

### Billing

- `POST /v1/billing/checkout` (signed in): `{url}` of the payment page for AeroBeat
  Premium ($5/month). Promotion codes are accepted. An athlete who joined through a
  friend's invite and has never subscribed gets a free trial; the response then adds
  `trialDays` (30). See [Referrals](#referrals).
- `POST /v1/billing/portal` (signed in): `{url}` of the page to cancel or change card.
- `POST /v1/billing/webhook`: payment provider events only (signature-verified). Sets
  the athlete to paid or free; never changes an admin.

### `POST /v1/uploads`

Stage the athlete's own audio (raw bytes as the body; optional `?title=&artist=`).
Signed-in only, 64 MB maximum, must be a real audio file. Returns `201 {provider:
"upload", mapId}`, where `mapId` is the file's SHA-256, so one file is one map. Then
pick it with `POST /v1/picks` using that `mapId`. The service deletes the
audio after generation; the athlete re-attaches the same file, checked by that hash.

### `POST /v1/picks`

The athlete chooses a song. The game calls this whenever a signed-in athlete starts a
song, from search or from a playlist. It adds the song to the athlete's library and
queues generation if no chart is cached yet.

Requires authentication. Body:

```json
{ "provider": "beatsaver", "mapId": "5aa2", "via": "playlist" }
```

`via` is optional: `"daily"` when the song came from today's daily playlist,
`"playlist"` when it came from any AeroBeat playlist (archive or For You). Leave it out
for a song from search. The handler also accepts `"recommended"`, which it treats like
`"playlist"`; any other value counts as a search pick. An optional `recipe` (as in the
lookup query) is still accepted.

What counts against the daily cap:

- **A first pick counts**, whether or not the chart is already cached. The cap is a
  server setting: today 12 new songs a day for paid, none for free.
- **Replays are free.** A song already in the library never counts again.
- **AeroBeat playlist songs are free.** With `via: "daily"`, a song in today's daily
  is free for every signed-in athlete. With `via: "playlist"`, a song in a released
  archive playlist is free for paid athletes. Free athletes only get the daily.

| Status | Body |
| :--- | :--- |
| `200` | `{state: "done", counted, chartKey, packageSha256, stars}`: chart is ready |
| `202` | `{state: "queued", counted, jobId, chartKey}`, `Location: /v1/requests/:jobId` |
| `400` | `invalid_request` (for example, no `mapId`) |
| `401` | `unauthenticated` — guests play the daily without picking |
| `403` | `forbidden_tier` — a free athlete picked a song outside today's daily |
| `429` | `quota_exhausted` — the cap is reached; library and playlist songs still work. `rate_limited` for YouTube's hourly limit |
| `500` | `generation_failed`, `internal` |
| `503` | `compute_unavailable` |

`counted` says whether this call used one of today's picks. Generation runs on a
worker, not inside the request; poll `GET /v1/requests/:jobId`. Paid picks queue ahead
of free work.

### `GET /v1/picks/today`

Signed in. `{tier, cap, used, left}`: how many new songs the athlete may still pick
today. The count resets at midnight US Eastern (05:00 UTC), the same time the daily playlist changes. Use it for "N new songs left today".

### `GET /v1/library`

Signed in. `{songs: [{song, addedAt, via}]}`: every song this athlete has added, where
`song` is `provider:mapId` (BeatSaver ids lowercase; YouTube links reduced to the
11-character video id) and `via` is `pick`, `daily` or
`playlist`.

### `POST /v1/requests`

Now an alias of `POST /v1/picks`, with the same body, rules and responses. New code
should call `/v1/picks`. `GET /v1/requests/:jobId` is unchanged.

### `GET /v1/requests/:jobId`

`{jobId, state, attempts}` with `state` one of `queued`, `leased` (running), `done`
(adds `chartKey`, `packageSha256`, `stars`) or `failed` (adds `error`). A failed job
is re-queued by requesting the same song again. Unknown id: `404`.

### Playlists

AeroBeat makes its own playlists: one daily playlist of 3–4 songs (about 20 minutes),
released each day at 05:00 UTC (midnight Eastern). Every released daily joins the
archive. A playlist looks like this (athletes never see the review log):

```json
{ "id": "…", "title": "Vice City Nights", "theme": "…", "date": "2026-12-01",
  "songs": [{ "provider": "beatsaver", "mapId": "5aa2", "title": "…", "bpm": 128, "seconds": 300 }] }
```

- **`GET /v1/playlists/daily`** (anyone, no sign-in): today's daily. If no playlist is
  scheduled for today, the service serves the least recently released archive playlist
  instead and adds `fallback: true`. Treat a fallback like any other daily. `404
  provider_not_found` only when there is no playlist at all.
- **`GET /v1/playlists`** (paid): `{playlists: […]}`, the archive, newest first.
  Free and guest: `403 forbidden_tier`.
- **`GET /v1/playlists/:id`** (paid, or anyone for today's daily): one released playlist.
  `404` for an unknown or unreleased id; `403` for an archive playlist without paid.
- **`GET /v1/playlists/mine`** (paid): the **For You** group.

**Removed after a copyright notice.**
- In the archive and from `GET /v1/playlists/:id`, a removed playlist comes back as a card: `{id, title, date, songs: [], removed: {reason: "copyright", at}, replacement: {id, title} | null}`.
  - The game shows "This playlist was removed after a copyright notice." and a "Play a similar playlist" button that opens `replacement`.
- When today's daily was re-pointed after a removal, the daily carries `swapped: true`.
  - The game shows "Today's original playlist was removed after a copyright notice, so here's another favourite." under the title.

### My Music

A paid athlete's private song library, personal playlists, and sharing with friends. The
design is in aerobeat-web-assembly `.plans/2026-12-02-my-music.md`; the code is
`aerobeat-bsgen-service/src/domain/music.js`.

**What a song is.** The athlete adds a song by uploading an audio file or pasting a
YouTube link. Either way the service stores a private copy for that athlete, and the song
becomes `{provider: "upload", mapId: <sha256 of the file>}`. Charts are cached by that
hash, so two athletes with the same file share one set of charts. Every new song uses one
of today's new-song picks, like any other first pick.

All routes need sign-in (`401 unauthenticated` otherwise). Adding songs and making
playlists needs AeroBeat Premium (`403 forbidden_tier` for free).

| Route | Body | Returns |
| :--- | :--- | :--- |
| `PUT /v1/me/rights` | `{accepted: true}` | `{rightsAcceptedAt}`: the account-level "I have the rights to what I upload" promise |
| `GET /v1/music` | — | `{tier, limits, usage: {songs, bytes}, rightsAcceptedAt, songs, playlists, sharedWithMe}` |
| `POST /v1/music/uploads` | `{sha256, bytes, ext, title?, artist?, attest: true}` | `201 {sha, uploadUrl, method: "PUT", headers, expiresIn: 3600, bytes}` |
| `POST /v1/music/uploads/:sha/complete` | — | The song, usually `state: "generating"` |
| `POST /v1/music/youtube` | `{url, title?, artist?, attest: true}` | `202 {youtubeId, state: "fetching"}`, or `201` with the song if the audio is already fetched |
| `POST /v1/music/:sha/retry` | — | The song, back to `generating` after a `failed` state. Uses no new daily pick |
| `DELETE /v1/music/:sha` | — | `{removed}`. Deletes the copy and drops the song from the athlete's playlists. Also cancels a pending YouTube link by its video id |
| `POST /v1/music/playlists` | `{title, songs: [{provider, mapId}]}` | `201` playlist `{id, owner, title, songs, shares, createdAt, updatedAt}` |
| `PUT /v1/music/playlists/:id` | `{title?, songs?}` | The playlist |
| `DELETE /v1/music/playlists/:id` | — | `{deleted}`; friends lose access |
| `PUT /v1/music/playlists/:id/shares` | `{friends: [athleteId]}` | The playlist. The list replaces the previous one; each new friend gets an inbox message |
| `GET /v1/music/shared/:owner/:id` | — | A playlist a friend shared with this athlete |

**Uploading a file.** 1) `POST /v1/music/uploads` with the file's SHA-256, exact size and
extension (`mp3`, `m4a`, `ogg`, `flac`, `wav`, `webm`). 2) `PUT` the raw bytes to
`uploadUrl` with the returned headers. The URL only accepts that exact size and expires in
an hour. 3) `POST …/uploads/:sha/complete`. The service checks the hash and that the file
is real audio, then queues chart generation. A mismatch deletes the upload and returns
`400 invalid_request`. An upload never completed frees its slot after an hour.

**A song in the list** looks like `{sha, song: "upload:<sha>", provider: "upload", mapId,
title, artist, bytes, source: "file" | "youtube", youtubeId?, state, error?, addedAt,
attestedAt}`. `state` is `generating`, `ready`, `failed`, `removed` (after a copyright
notice, with `removed: {reason, noticeId, at}`) or `missing` (historical bytes are unavailable).
Current valid counter-notice restoration returns retained audio without another upload; it cannot recreate bytes deleted under the older implementation. A pending YouTube link appears as `{youtubeId, title,
state: "fetching" | "failed", error?, addedAt}`. A link's size is known only once the
audio is fetched; if it is over `music.maxFileBytes` or the library's free space, the link
ends `failed` with the reason in `error`, nothing is stored, and it uses no slot.
`GET /v1/music` refreshes these states, so the game polls it while songs are generating.

**Playlists.** A song may be one of the athlete's own uploads or any song already in
their library (picked). Playlists can be shared only with friends, of any tier. A friend
plays the owner's copy of each uploaded song, and doesn't need their own.

**Playing the audio.** `GET /v1/maps/upload/:sha/audio` redirects (`302`) to a short-lived
URL for the athlete's own copy, or for a sharing friend's copy. Add `?as=url` to get
`200 {url, expiresIn: 3600}` instead. Without a copy to play: `403 forbidden_tier`, or
`410 taken_down` if the song was removed after a copyright notice. The charts download
the usual way from `GET /v1/maps/upload/:sha/package`.

**Limits** are server settings (`/v1/admin/settings`), per tier where shown:

| Setting | Free | Paid | Admin |
| :--- | :--- | :--- | :--- |
| `music.<tier>.maxSongs` | 0 | 500 | 100,000 |
| `music.<tier>.maxBytes` (library total) | 0 | 3 GB | 1 TB |
| `music.<tier>.maxPlaylists` | 0 | 50 | 1,000 |
| `music.<tier>.maxShareFriends` (per playlist) | 0 | 25 | 100 |
| `music.maxPlaylistSongs` | 100 | 100 | 100 |
| `music.maxFileBytes` (one file) | 64 MB | 64 MB | 64 MB |

YouTube links also count against the hourly YouTube limit (`429 rate_limited`).

**Errors.**

| Status | Code | When |
| :--- | :--- | :--- |
| `400` | `invalid_request` | Bad hash, size, type or link; `attest` not `true`; the uploaded file does not match its hash or is not audio; sharing with someone who isn't a friend |
| `403` | `forbidden_tier` | Free tier; or playing audio without a copy |
| `403` | `uploads_disabled` | The account has reached the copyright strike limit (see [DMCA](#admin-copyright-notices-dmca)) |
| `404` | `provider_not_found` | No such song, upload or playlist; `complete` before the file arrived |
| `409` | `input_stale` | The song or YouTube link is already in the library |
| `410` | `taken_down` | The file or video was removed after a copyright notice and can't be added again or played |
| `422` | `audio_unavailable` | `retry` when the stored file is gone; remove and add it again |
| `429` | `quota_exhausted` | Library full (songs or bytes), today's new-song picks used, too many playlists, songs or shared friends |
| `429` | `rate_limited` | Too many YouTube links this hour |

### Inbox

- **`GET /v1/inbox`** (signed in): returns `{items: [{id, kind, title, body, link?, at, read}], unread}`, newest first.
  - `kind` is `dmca_removed`, `dmca_restored` or `playlist_shared`.
  - Copyright messages name the claimant (a name or a company), never their contact details. They never name other athletes.
- **`POST /v1/inbox/:id/read`** marks one message read.

```json
{ "name": "For You", "playlists": [
  { "slot": "recommended", "title": "Recommended", "basis": "taste", "playlist": { "…": "…" } },
  { "slot": "popular", "title": "Popular", "playlist": { "…": "…" } },
  { "slot": "new_to_you", "title": "New To You", "playlist": null } ] }
```

All three come from the archive:

- **Recommended:** the archive playlist that best matches the athlete's taste (tags,
  artists and tempo of their library and played songs), skipping ones played in the last
  14 days. With no taste yet, it uses the Popular pick and `basis` is
  `popular-fallback`.
- **Popular:** a pick from the 25 playlists most athletes played in the last 30 days.
  It stays the same all day and changes daily.
- **New To You:** the newest archive playlist the athlete has never played.

Any slot may be `null` (for example, New To You once everything is played). Hide an
empty slot.

### `POST /v1/activity`

Signed in. Records one thing the athlete did. Returns `201 {id}`. The game should send:

- one `playlist_play` event when a playlist **starts**;
- one `song_play` event when a song **finishes** (or the athlete quits it, with
  `completed: false`);
- a second `playlist_play` event when the playlist **finishes**, with `completed: true`,
  `durationSec`, the playlist's total `score.points`, and `partial: true` if the athlete
  skipped or rewound.

| Field | Type | Notes |
| :--- | :--- | :--- |
| `kind` | `song_play` or `playlist_play` | Required |
| `song` | string `provider:mapId` | Required for `song_play` |
| `playlist` | string, playlist id | Required for `playlist_play`; also send it on a `song_play` inside a playlist |
| `durationSec` | number | Seconds actually played |
| `completed` | boolean | Finished the song, or (on `playlist_play`) the playlist |
| `partial` | boolean | v3. On a finished `playlist_play`: `true` when the athlete skipped or rewound. A partial play never sets a playlist best |
| `completionId` | string, 1–128 identifier characters | Stable per actual workout run; retries reuse it. See [Account achievements](#account-achievements) |
| `context` | `workout`, `preview`, `test` or `replay` | Only explicit `workout` may earn achievements |
| `mode` | `flow` or `boxing` | |
| `input` | `webcam`, `vr`, `mouse`, `touch`, `gamepad` or `keyboard` | |
| `difficulty` | string | For example `Hard` |
| `score` | `{points, accuracy, combo}` | Numbers, all optional |
| `calories` | number | Optional estimate |
| `punches` | number, 0–100000 | Boxing punches landed (community totals) |
| `hits` | number, 0–100000 | All judged hits, Flow and Boxing (community totals) |
| `region` | two capital letters | The athlete's country, ISO 3166-1 alpha-2. Dropped when the athlete set `regionOptOut` |
| `ratingKey` | `flow-webcam`, `flow-vr`, `boxing-webcam` or `boxing-vr` | v2. Which athlete rating this play updates |
| `sections` | list of `{stars, notes, s}` | v2. Per-section results, at most 64 (extra ones are dropped). `stars` 0–10 is the section's chart difficulty, `notes` 0–10000 the notes judged, `s` 0–1 the weighted hit rate. A section missing any of the three is dropped |
| `accuracy` | number, 0–100 | v2. Song accuracy in percent |
| `avgStars` | number, 0–10 | v2. Note-weighted average stars of the sections played |

Unknown `kind`, `mode`, `input` or `ratingKey` is `400 invalid_request`. Other fields
are optional; out-of-range numbers are dropped. Stored events carry `schema: 3` since
2026-12-01 (v3 added `partial`; v2 added the rating fields). These events feed Popular, Recommended and New To You, and later
leaderboards, fitness tracking and rewards. `POST /v1/plays` is an older name for the
same route; `aerobeat-web-api`'s `postPlay` now uses `/v1/activity`.

**Rated plays.** When a `song_play` has a `ratingKey` and at least one valid section,
the server updates that athlete rating, stores the before/after values on the event, and
returns the new rating view with the id:

```json
{ "id": "2026-12-01T19:00:00.000Z#ab12cd", "rating": { "ratings": { "…": "…" }, "score": 54, "…": "…" } }
```

The rating shape is under [Athlete rating](#athlete-rating). A `rating` field sent by the
client is ignored; the server computes it.

**Friends summary.** For an athlete who has answered the age step, every `song_play` and
`playlist_play` also updates their friends summary (streak, week, recent workouts, bests).
A **playlist best** is recorded only from a finished `playlist_play` (`completed: true`,
`score.points` above 0, and `partial` not `true`). A partial finish still shows in the feed
but sets no best; the start event shows nowhere. The game does not send the finish event
yet, so no bests are recorded so far. A failure in this step never loses the play.

### Account achievements

**Source contract reviewed December 4.** `GET /v1/me/achievements` requires the current
signed-in athlete, not a generic admin token. It returns
`{completedWorkouts, earnedThemeIds, canEquipRewards, achievements, grandfathering}` with
`Cache-Control: private, no-store`. There is no cross-account lookup or client grant route.

Each achievement has `id`, `name`, `earnedAt` (null until earned), and either a count
`requirement` or a seasonal `window: {from,to}`. A theme award adds
`reward: {kind:"theme",id}`. Windows are start-inclusive/end-exclusive UTC and repeat annually.

| Achievement | Earning rule | Theme reward |
| :--- | :--- | :--- |
| `first-steps` (First Steps) | One completed workout | None |
| `aero` (Aero) | Five completed workouts | `frutiger-aero` |
| `winter-visitor` (Winter Visitor) | A completed workout December 18–26 UTC | `winter-holidays` |
| `midnight-mover` (Midnight Mover) | A completed workout December 28–January 2 UTC | `new-years` |

The winter window ends December 27 at 00:00 UTC; New Year's ends January 3 at 00:00 UTC.
Seasonal entries have no count requirement. Free athletes earn on the same terms as paid
athletes. Only **currently paid/admin** athletes get `canEquipRewards:true`; downgrade
retains earned ownership but not permission to equip. Aqua remains the default.
`grandfathering.status:"no_reliable_server_evidence"` means historical Aero ownership
is not inferred from a theme selection or browser storage. Backfill needs reliable server
history and an approved migration. See [theme entitlements](themes-and-theme-kit.md).

**Completion producer.** Use the existing authenticated `POST /v1/activity` route:

```json
{"kind":"playlist_play","playlist":"workout-reference","completed":true,"partial":false,"context":"workout","completionId":"unique-run-id"}
```

Create `completionId` at actual scored workout-run creation, not when opening the
collection. It must be 1–128 letters, digits, `_`, `.`, `:` or `-`. Reuse it on retries;
a new actual exercise run, including repeating a Library workout, needs a new ID.
Private/local playlists use their own playlist reference through the same route.
The completion's first server timestamp wins through an atomic account-scoped insert.
Readback derives awards from those immutable timestamps, including seasonal qualification.

Only `playlist_play` with **all four** of `completed:true`, `partial:false`, explicit
`context:"workout"` and a valid `completionId` can count. Previews/Test (`preview`/`test`),
recorded playback (`replay`), start/abandoned/partial runs, per-song events and legacy
events missing the ID or context do not award. No minimum score or duration is imposed;
this is validated client-reported completion, not anti-cheat or physical-workout proof.

With achievements composed, the normal `201` activity response adds
`achievements:{counted:true|false}`. `false` means ineligible or already recorded, not a
failed activity request. Unknown contexts or malformed IDs return `400 invalid_request`.
Retry-stability applies to the award, not every other activity consumer. Friends-only
self/admin resets retain achievements; actual account deletion clears them. The current
under-13 account-removal handler explicitly invokes cleanup; other account-removal
adapters must do so too.

**Evidence boundary:** service `4690541`, vendor `1a81875` and the achievements deployment
plan record an 82-assertion installed operator run using synthetic activity and scoped
cleanup. That dated backend result is not fresh production verification, real gameplay,
rendered-theme acceptance or live seasonal earning. This docs pass performed no deployment.

### Friends ghosts

**Source/backend integration contract reviewed December 4.** A ghost is an explicitly
shared, completed **numeric movement recording**, not video/audio or a diagnostic export.
Per-run `shareWithFriends:true` consent is independent of Capture Data opt-in and the
Friends score-sharing switch. Neither existing preference authorizes ghost sharing.
All routes below require the signed-in athlete, reject generic admin tokens, and return
private/no-store responses. See [Friends ghosts flow](friends-and-social.md#opt-in-friends-ghosts).

| Route | Request / response |
| :--- | :--- |
| `POST /v1/ghosts` | Body `{requestId,shareWithFriends:true,completed:true,format,schemaVersion,byteSize,compatibleIdentity,score}`. Returns `201 {ghostId,uploadUrl,expiresIn:3600,maxBytes:10485760,byteSize}`. |
| `POST /v1/ghosts/:id/complete` | Owner only, after PUT of exactly `byteSize` bytes to the upload URL. Returns `{ghostId,published:true}` after validating the stored bytes and copying them to a separate published key. |
| `POST /v1/friends/ghosts/find` | Body `{compatibleIdentity}`. Returns `{ghosts:[{ghostId,athleteId,name,score,format,schemaVersion,compatibleIdentity}]}`; never movement URLs. |
| `GET /v1/ghosts` | Owner-only list `{ghosts:[{ghostId,score,format,schemaVersion,compatibleIdentity,published,createdAt}]}`. Includes pending uploads, excludes withdrawn rows, no URLs. Available after reload/downgrade or Friends being turned off. |
| `GET /v1/ghosts/:id` | Published source fields (as in find) plus `{downloadUrl,expiresIn:3600,byteSize}`. Rechecks current access before issuing a private URL. |
| `DELETE /v1/ghosts/:id` | Owner only. Returns `{ghostId,withdrawn:true}`; stops new discovery/download authorization. Available after downgrade or Friends being turned off. |

`requestId` uses the same 1–128 identifier-character syntax as `completionId`. Reuse it
only for the same run and identical metadata; changed content needs a new ID. A retry
cannot reverse withdrawal. `score` is finite and nonnegative, not a verified score claim.
The compressed cap is **10 MiB**. Supported pairs are camera
`aerobeat/play_movement_recording`, schema 2 (`.jsonl.gz`), and XR
`aerobeat-xr-capture`, schema 1 (`.abxc.gz`). The format must match `inputKind`.
Actual-file validation is required; supplied metadata cannot bypass it. The original
numeric file retains its configuration and calibration. Pending files are not discoverable.

`compatibleIdentity` has exactly these required fields: `package`, `variant`, `chart`,
`mode`, `ruleset`, `recipe`, `mapHash`, `scoreIdentityHash`, `modifiers`, `inputKind`,
`gameSetup`. `modifiers` are unique sorted strings; `inputKind` is `camera` or `xr`.
Other values retain the client's JSON shape. Matching is exact, including nested values
(object key order is immaterial); no compatibility is guessed or relaxed.

**Current access, not an old entitlement:** Free owners may publish. Creating/finalizing
requires valid teen/adult age, Friends enabled and unrestricted standing. Discovery and
non-owner downloads require current paid/admin tier and both participants' valid age,
enabled/unrestricted Friends profiles, mutual current friendship and no block in either
direction. A stale search result does not authorize a later download. The owner can still
read published recordings, list and withdraw after downgrade or Friends off.

**Withdrawal is not immediate erasure.** Already issued private URLs remain usable until
their normal **one-hour expiry**, and downloaded data cannot be recalled. Withdrawal
keeps bytes for that expiry. Friends-only deletion/reset retains owner recordings but
stops friend access. Actual account removal is different: `ghosts.forget` withdraws all
indexed runs, deletes pending/published objects and full metadata/index entries, keeping
only an opaque ghost-ID withdrawal timestamp without athlete or movement data. The
under-13 handler calls it explicitly; other account-removal adapters must also call it.
Existing PUT grants cannot be individually recalled and retain normal one-hour expiry;
this source introduces no new storage lifecycle or revocation policy.

Missing/unavailable/withdrawn ghosts use `404 provider_not_found`; invalid consent,
identity, format, size or changed retry metadata uses `400 invalid_request`. Missing
required age uses `403 age_required`; tier or enabled/unrestricted-Friends refusals use
`403 forbidden_tier`. Cross-owner access does not expose private recordings.

**Evidence boundary:** `fd4b38f`, `90a4452` and `87ddd2b` implement the source contract;
vendor `88a7813` composes it. The archived Ghosts deployment/status plans record a
54-assertion installed API/storage run with synthetic numeric camera bytes and 36 cleanup
checks. This is dated operator evidence, not current production deployment verification,
physical gameplay/rendering acceptance, an elapsed-hour URL-expiry trial or a live XR
recording trial. This docs pass made no live account or deployment changes.

### `GET /v1/community`

Community totals, open to anyone, refreshed hourly. Query: `window=7d` (default) or
`30d`; optional `playlist=<id>`, `song=<provider:id>`, `region=<ISO country code>`.

```json
{"window":"7d","updatedAt":"…","global":{"athletes":120,"plays":980,"minutes":3400,"punches":410000},
 "playlist":{"id":"daily-2026-12-02","athletes":42,"plays":160,"minutes":560,"punches":61000},
 "song":{"id":"beatsaver:562b2","athletes":17,"plays":25,"minutes":80,"punches":9000},
 "region":{"code":"US","athletes":70,"plays":600,"minutes":2100,"punches":250000}}
```

Totals come from `song_play` events: send `durationSec`, `hits` (all judged hits, Flow and Boxing), `punches` (Boxing) and `region`
(the athlete's country, ISO 3166-1 alpha-2) so minutes and punches count. A
`playlist_play` counts the athlete toward that playlist's weekly athletes. A country with fewer than 50 athletes in the window returns `{code, hidden: true}`. Athletes can opt out of country with `PUT /v1/me/prefs {"regionOptOut": true}`; their region is then never stored.

### Friends

Friends, feed, notifications and referrals. Added 2026-12-01; live on the API, not yet used
by the game. What the feature does, and why, is on [Friends and Social](friends-and-social.md).

**Auth rules for every route in this section:**

- A signed-in athlete is required (Cognito or AeroBeat session token). The admin token gets
  `401 unauthenticated`. The only exception is the email unsubscribe link.
- Until the athlete answers the age step, these routes answer `403 age_required`.
- Most routes also need Friends turned on; otherwise `400 invalid_request` ("turn Friends on
  first").
- Limits answer `429 rate_limited`. An unknown request, workout or referral is
  `404 provider_not_found`.

#### Age and own profile

- **`PUT /v1/me/age`** `{month, year}`: sets or corrects the age band; repeat corrections are accepted (bsgen `d7a422a`). Existing identities and choices are retained. Teen restrictions are reapplied, and active or pending SMS is stopped for non-adults. Becoming adult does not opt anyone into sharing or messages.
    - 13 or over: `{band: "adult" | "teen", profile}`. The profile is created with Friends on,
      every category shared, and a new friend code. Teens get handle search and score
      sharing off and locked.
    - Under 13: `{band: "under13", removed: true}`. The sign-in account and athlete record are
      deleted; the game continues as a guest.
- **`GET /v1/friends/me`**: the athlete's own profile.

    ```json
    { "enabled": true, "handle": "sam#4821", "code": "K7QM-2P", "searchable": true,
      "share": { "workouts": true, "streak": true, "week": true, "bests": true, "score": true },
      "ageBand": "adult", "locks": [], "handleChangeableAt": "…" }
    ```

    `handle` is `null` until chosen. A teen has `locks: ["searchable", "share.score"]`.
- **`PUT /v1/friends/me`** with any of `{enabled, searchable, share: {…}, handle}`: returns
  the profile. Unknown fields, a locked setting turned on, a blocked word, or a handle change
  within 30 days is `400 invalid_request`. `handle` is the name only (3–16 letters, digits or
  underscores); the service adds the number.
- **`POST /v1/friends/code/rotate`**: a new friend code; the old one stops working. Returns
  the profile.
- **`DELETE /v1/friends/me`**: the athlete deletes all their friends data: handle, code, both
  sides of every friendship and request, their blocks, summary, and reactions given and
  received. It also opts their phone number out of SMS. Works while Friends is off. Returns
  `{deleted: true}`. Only the age band stays, with Friends off and default settings;
  `ageRequired` stays `false`. Age corrections are still accepted without re-enabling Friends.

#### Friend graph

- **`POST /v1/friends/requests`** with exactly one of `{code}`, `{handle: "sam#4821"}` or
  `{invite: "<token>"}`. Returns `{sent: true}`, plus `already: true` if already friends or
  `friends: true` if the other athlete had already asked you. The answer is the same when the
  code is unknown, the athlete blocked you, or they have Friends off. Handle search by a teen
  is `400`. Sending to your own code is `400`.
- **`POST /v1/friends/requests/:athlete/accept`**: `{friends: true}`.
  **`…/decline`**: `{declined: true}`.
- **`GET /v1/friends`**: the lists, with handles only.

    ```json
    { "friends": [{ "athleteId": "…", "handle": "sam#4821", "active": true, "since": "…" }],
      "incoming": [{ "athleteId": "…", "handle": "…", "active": true, "at": "…" }],
      "outgoing": [], "blocked": ["<athleteId>"] }
    ```

- **`DELETE /v1/friends/:athlete`**: `{removed: true}`. Silent; both sides; reactions removed.
- **`POST /v1/friends/:athlete/block`**: `{blocked: true}`. Removes the friendship, requests
  and reactions. **`DELETE …/block`**: `{blocked: false}`.
- **`POST /v1/friends/invites`**: `201 {token, url, expiresAt}`. The URL is
  `https://www.aerobeat-workouts.com/f/<token>`; it lasts 7 days and 10 uses.
- **`POST /v1/reports`** `{athlete, reason}`, where `reason` is `offensive_handle`,
  `harassment` or `cheating`: `201 {reported: true}`. At most 20 a day.

Limits (server settings `friends.*`): 100 friends, 20 pending outgoing, 30 requests a day,
10 code or handle lookups a minute, 200 reactions a day.

#### What friends see

Times are never returned: only `when`, one of `"today"`, `"this week"` or `"earlier"`.
Each friend's fields appear only when that friend shares the category.

- **`GET /v1/friends/view`**: friend cards and the weekly card.

    ```json
    { "cards": [{ "athleteId": "…", "handle": "sam#4821", "streakDays": 12,
                  "week": { "minutes": 64.5, "songs": 18 },
                  "bests": { "daily-2026-12-01": { "points": 48200, "when": "today" } },
                  "workouts": [{ "id": "q3Xk…", "playlist": "…", "minutes": 21.4, "points": 48200, "when": "today" }],
                  "score": 54 }],
      "week": { "total": 412, "rows": [{ "athleteId": "…", "handle": "…", "minutes": 80, "self": true },
                                       { "athleteId": "…", "handle": "…", "minutes": 64.5 }] } }
    ```

    The weekly rows list you first, then friends by most recent play. They are never ranked
    by minutes.
- **`GET /v1/friends/feed`**: `{items: […]}`, up to 50, newest first, mixing your own and
  friends' workouts (`id`, `playlist` or `song`, `minutes`, `points`, `when`). Your own items
  have `self: true` and `reactions: [{handle, emoji}]`. A friend's items have `counts`
  (emoji → number) and `mine` (your reaction or `null`).
- **`PUT /v1/friends/feed/:athlete/:workoutId/reaction`** `{emoji}`, where `emoji` is
  `thumbs_up`, `hundred`, `high_five`, `heart` or `fire`: `{reaction}`. One per friend per
  workout; a new one replaces the old. **`DELETE`** the same path: `{reaction: null}`. Only
  on a friend's shared workout, never your own.
- **`GET /v1/friends/playlist/:id`**: `{playlist, mine: {points, when} | null, friends:
  [{athleteId, handle, points, when}]}`, newest first.
- **`GET /v1/friends/news`**: `{lines: […]}`, at most 5. Each line has a `kind`:
  `group_week` (`minutes`), `friend_beat_your_best` or `you_beat_friend_best` (`handle`,
  `playlist`, `title`), or `friend_streak` (`handle`, `days`). The game writes the words.
- **`GET /v1/me/trends`** (paid or admin; others `403 forbidden_tier`):
  `{weeks: [{week: "2026-W49", minutes, songs, points}]}`, up to 26 weeks, oldest first.

#### Notifications

Sending is **off** until email and SMS providers are ready (settings `notify.email.enabled`
and `notify.sms.enabled`). Until then events are queued and held, never sent.

- **`GET /v1/notify/me`**:

    ```json
    { "email": { "friend_request": true, "request_accepted": true, "reactions_digest": false,
                 "weekly_digest": false, "referral_earned": true },
      "sms": { "on": false, "available": true }, "tz": null,
      "consentText": "Text me AeroBeat friend alerts. …" }
    ```

    With SMS on, `sms` is `{on: true, phone: "***-***-1234"}`. `tz` is `null` until the game
    sends the browser's time zone; there is no default. For a teen, `available` is `false`,
    `consentText` is `null`, and the email defaults are `friend_request: true` with every
    other event `false`.
- **`PUT /v1/notify/me`** `{email: {<event>: bool}, tz}`: change email switches and the
  time zone (an IANA name such as `Europe/London`). Returns the settings. A teen turning on
  any email other than `friend_request` is `400 invalid_request`.
- **`POST /v1/notify/sms/start`** `{phone, consent: true, tz}`: adults only, US mobile
  numbers only. Show `consentText` next to an unticked box; `consent` must be `true`. `tz` is
  the browser's time zone (`Intl.DateTimeFormat().resolvedOptions().timeZone`); it is
  required unless one is already saved, and is saved for quiet hours. Sends a 6-digit code
  (15 minutes, at most 5 a day). Returns `{sent}`, plus `pending` while sending is off.
- **`POST /v1/notify/sms/confirm`** `{code}`: `{on: true}`. Records the consent proof. Five
  wrong tries end the attempt.
- **`DELETE /v1/notify/sms`**: opt out, `{on: false}`. The consent proof and the opt-out
  record are kept for 5 years after this, then expire.
- **`GET /v1/notify/alerts`**: `{requests}`, the number of pending friend requests (for the
  in-game dot).
- **`GET /v1/notify/unsubscribe?a=&t=`**: no sign-in. The one-click link in every email;
  turns off all email for that athlete. Returns `{unsubscribed: true}`; a bad link is `400`.

Delivery rules: an alert that can go by SMS (friend request, free month earned) goes by SMS
**instead of** email when the athlete has SMS on. Over the text cap (1 a day, 3 a week) it
falls back to email if that event's email switch is on; otherwise it is dropped and shows
only in the game.

#### Referrals

- **`GET /v1/friends/referrals`**: `{referrals: [{state, at}], freeMonths}`. `state` is
  `joined`, `paid`, `credited`, `void`, `no_reward` or `capped`; `freeMonths` counts
  `credited`. Invitees are not named.
- A referral is recorded automatically when a brand-new account sends a friend request with
  an invite token or friend code. There is no separate call.

### `GET /v1/stats/popular`

Paid. `{window: "30d", playlists: [{kind, id, athletes}], songs: […]}`: the top 25
playlists and songs by unique athletes over 30 days. Rebuilt at most once a day. Only
counts are shown, never who played.

### Athlete rating

The **athlete rating** measures how hard a chart an athlete can play comfortably. It is
kept as four separate ratings, one per mode and input family: `flow-webcam`, `flow-vr`,
`boxing-webcam` and `boxing-vr`. Each rating is `R` (skill, in chart stars: Easy 2 to
ExpertPlus 6), `sigma` (uncertainty) and `sections` (how many sections it is based on).
A new rating starts at `R` 2, `sigma` 1.5. The athlete sees one **score** from 0 to 100,
blended from the four ratings by play time in the last 30 days. The model and its
reasons are on [Athlete score](athlete-score.md). The math is one pure module shared by
the game and the server (`src/domain/athlete-rating.js`, vendored from
`aerobeat-web-gameplay`).

All three routes need a signed-in athlete (`401 unauthenticated` otherwise). They exist
since 2026-12-01.

**`GET /v1/rating`** (any signed-in tier): the rating view.

```json
{ "ratings": { "flow-webcam": { "R": 3.1, "sigma": 1.2, "sections": 24 },
               "flow-vr": null, "boxing-webcam": null, "boxing-vr": null },
  "playSeconds30d": { "flow-webcam": 540 },
  "blended": 3.1, "score": 32, "updatedAt": "2026-12-01T19:00:00.000Z" }
```

A rating the athlete has never played is `null`. `score` is
`round((blended − 1.5) / 5 × 100)`, clamped to 0–100. An athlete with no rating at all
gets a new rating's score.

**`POST /v1/rating/claim`** (any signed-in tier): adopt the ratings a guest built before
signing in. Guests keep their ratings in the browser's session storage and send nothing
to the server.

```json
{ "ratings": { "flow-webcam": { "R": 3.2, "sigma": 1.1, "sections": 12 } } }
```

- It works **once**, and only while the account has no rating yet. Otherwise it is
  `400 invalid_request`.
- The server bounds each value: `R` at most 6.5, `sigma` between 0.5 and 1.5,
  `sections` 0–10000. Unknown keys and non-numbers are skipped. With nothing valid left,
  the claim is refused with `400`.
- Returns `200` with the rating view above.

**`GET /v1/rating/history?days=90`** (paid or admin; free athletes get
`403 forbidden_tier`): rating points over time, for a chart. `days` is 1–365, default 90.

```json
{ "days": 90, "points": [{ "day": "2026-12-01", "ratingKey": "flow-webcam", "R": 3.1 }] }
```

There is one point per day and rating key: the rating after the last rated play that
day (UTC date). Points are oldest first.

### Capture Data

**Capture Data** is the recorded movement of one play (for example webcam pose tracking
over the song). The game uploads it as one compressed file. The file goes straight
between the game and storage (Amazon S3) through short-lived **presigned URLs** (links
signed to allow one upload or download for a limited time); the API never carries the
bytes. Added 2026-12-01.

Every capture route needs a signed-in athlete; guests and the admin token get
`401 unauthenticated`. An athlete only ever sees their own captures. Recording is on by
default; check `capture` in `GET /v1/me` before uploading.

1. **`POST /v1/captures`** (no body): get an upload link.
   Returns `201 {captureId, uploadUrl, expiresIn: 3600, maxBytes: 10485760}`. An
   athlete who opted out gets `403 forbidden_tier` ("Capture Data is turned off for
   this account").
2. **`PUT` the file to `uploadUrl`** with `content-type: application/octet-stream`,
   within one hour. The file is stored as `captures/<athleteId>/<captureId>.bin.gz`.
   Keep it under `maxBytes` (10 MB).
3. **`POST /v1/captures/:captureId/complete`**: record the capture. Body:

    ```json
    { "map": "beatsaver:562b2", "mode": "flow", "input": "vr",
      "difficulty": "Hard", "durationSec": 180, "bytes": 204800 }
    ```

    Returns `201 {captureId, recorded: true}`. Calling it again for the same capture is
    safe and returns `200 {captureId, recorded: true, repeat: true}`. A malformed id or
    an unknown `mode`/`input` is `400 invalid_request`.

Reading captures back:

- **`GET /v1/captures`**, optional `?map=provider:mapId`:
  `{captures: [{captureId, map, at, mode, input, difficulty, durationSec, bytes}]}`.
- **`GET /v1/captures/:captureId`**: `{captureId, downloadUrl, expiresIn: 3600}`.

Capture files are meant to be deleted after 90 days by an S3 lifecycle rule. The
record of the capture stays in the athlete's activity. As of 2026-12-01 the rule was
applied by hand: the `aerobeat-vendor-aws` commit that added it says so, but
`ops/deploy.sh` still sets a bucket lifecycle with no `captures/` rule. Re-running
deploy may therefore remove the 90-day rule. Check the bucket's lifecycle after a
deploy.

### `GET /v1/maps/:provider/:mapId/audio`

Server-delivered audio, for sources a browser cannot reach. Today that is YouTube
only. The service extracts YouTube audio itself, because a browser cannot, and keeps
it at most 24 hours.

| Status | Body |
| :--- | :--- |
| `200` | The exact audio the charts were generated from; `x-aerobeat-expires` header |
| `422` | `audio_unavailable`: not a server-delivered source, or expired |

The manifest's `source.serverDelivered` says which path to use. When it is true, fetch
`/audio`; the SHA-256 in `verify` matches those bytes exactly. BeatSaver archives allow
cross-origin requests (`access-control-allow-origin: *`, checked 2026-11-29), so the
browser fetches BeatSaver audio directly and the service never sends it.

### Map identity is the source's normalized id

`mapId` may be a form the source understands. For YouTube that includes full URLs such
as `watch?v=` and `youtu.be/` links. The service normalizes it, so one video is one
cache entry and one takedown target. Since 2026-12-01 the same rule applies to the song keys
used for picks, the library and package or audio entitlement, so a song picked by its full
YouTube link is recognised when the game later asks for it by video id.

### Versions

Recipes may name a `version`: `stable` (default), `preview`, `legacy`, or the exact
bsgen version of one of them. Stable is backfilled. Preview generates on request and is
never backfilled. Legacy serves cached charts only and never generates. Anything else
is `version_unavailable`, with the served versions listed in the message.

### Admin: takedown

`DELETE /v1/admin/maps/:provider/:mapId` with body `{ "reason": "…" }`. Admin accounts
only; the reason is required. Removes that map's charts across all versions and writes
a **tombstone**, so the map is never regenerated. Requests for it then return
`410 taken_down`. `POST /v1/admin/maps/:provider/:mapId/restore` (also with a reason)
lifts the tombstone; the next request regenerates. Every takedown and restore is
logged with actor, time, reason, and the charts removed.

### Admin: copyright notices (DMCA)

Except for the public intake and locator routes below, these routes require an admin account. This describes service source as of 2026-12-03 (`a157c3d`), not a legal compliance certificate or proof that every route has been exercised live. The owning plan is assembly `.plans/2026-12-02-dmca-tombstone.md`.

**Public intake:** `POST /v1/dmca/notices` accepts `claimant:{name,email,address,phone}`, `work`, `locations`, `signature` and `statements:{goodFaith:true,accuracyAuthority:true}`. Optional `context:{playlistId,playlistSource,songKeys}` provides locator hints, not reviewed material mappings. The response is only `{id,status:"received"}`; receipt is not a takedown. Full contact details and affirmed wording stay in the protected record. The desktop copyright-help form uses this route without requiring an account.

`GET /v1/dmca/playlists/:id` returns only already-released playlist/song identifiers, titles and artists for legal identification. It returns no audio, charts, private content or operator fields. Manual location entry remains available when lookup fails.

**Human review:** the protected, contact-free `GET /v1/admin/dmca/review-queue` lists received notices oldest first, including unresolved or suspicious ones. Derrick is the designated agent and reviews within two business days, using the UTC U.S. federal business calendar. A 24-elapsed-hour internal flag is not a weekend staffing promise. Incoming-mail watchdog coverage remains conditional on the human-owned forwarding rule being configured and verified; queue alerts do not action notices.

**Record a notice.** `POST /v1/admin/dmca/notices` with body:

```json
{"claimant": {"name": "…", "contact": "…"}, "work": "…", "items": [{"kind": "song", "key": "beatsaver:<id> | youtube:<id> | upload:<sha256>"} | {"kind": "playlist", "id": "…"}]}
```

The notice starts in status `received`. The other routes, all under `/v1/admin/dmca`:

| Route | What it does |
|---|---|
| `GET notices` | Lists notices. |
| `GET notices/:id` | Shows one notice. |
| `GET notices/:id/plan` | Dry run for a recorded notice. Writes nothing. |
| `POST plan` with a notice body | Dry run for an unrecorded notice. Writes nothing. |
| `POST notices/:id/action` | Acts on the notice (see below). |
| `POST notices/:id/reject {reason}` | Closes a notice that fails §512(c)(3). |
| `PATCH notices/:id {items}` | Maps unresolved public locations to song/playlist IDs while received; does not remove anything. |
| `POST notices/:id/counter` | Records a complete valid counter-notice (see below). |
| `POST notices/:id/lawsuit {note?}` | Records court action and blocks automatic put-back. |
| `POST notices/:id/restore` | Applies normal timing, validation and court checks to this notice only. |
| `POST run` | Runs due restores across notices; not a substitute for a single-case test. |
| `GET strikes/:athlete` | Inspects copyright standing. |
| `POST strikes/:athlete {noticeId,decision,reason}` | Human decision: `confirmed` or `reversed`. |
| `GET accounts/:athlete` | Inspects account standing and audit. |
| `POST accounts/:athlete {decision,reason}` | Separate reviewed `terminate` or `reinstate` decision. |

**What the dry run reports:**
- the songs to tombstone and the objects to delete;
- the playlists to remove, each with its replacement;
- each calendar day and its new playlist (`unreplacedDays` lists days with no replacement);
- the people to notify and the strikes to add.

**What `action` does:**
1. Tombstones the material and removes access. Retained content stays restricted; private audio is quarantined and its former serving key is removed, preventing old signed URLs from fetching it. Regeneration/re-upload remains blocked.
2. Removes affected playlists and applies the existing clean-calendar-replacement behavior. This is not permission to resume general curation or replace schedules outside a reviewed notice.
3. Records an allegation, **not a confirmed strike**. A separate authenticated human decision confirms or reverses infringement.
4. Queues affected-athlete inbox/email notifications and retains notification IDs. Copyright email uses the existing `[AeroBeat-DMCA]` subject tag. SES acceptance alone is not received-delivery proof, and copyright mail does not enable social email/SMS.

**Account review:** the fixed published threshold is three active, human-confirmed infringements within 365 days. Pending, disputed, reversed, expired and unreviewed historical records do not count. Reaching the threshold blocks uploads; termination is a separate reviewed decision denying authenticated service access, including stale bearer identities. Data is retained and billing management remains available. Reinstatement needs a reviewed count below the threshold; a counter-notice does not silently reinstate an account.

**Complete counter-notice:** supply `from:{name,email,address,phone}`, `material`, `signature`, `jurisdiction`, and `statements:{mistakePerjury:true,jurisdictionConsent:true,serviceConsent:true}`. Protected records retain the complete affirmed copy for claimant forwarding. The associated strike becomes disputed. Put-back occurs after the 10-business-day lower bound, within the 14-business-day window, unless court action is recorded. Calculations preserve receipt time and exclude UTC weekends and observed U.S. federal holidays; this calendar convention is not legal certification.

The restore returns the **same retained content/access**, without requiring reupload or chart regeneration, and reverses the strike with audit retained. Other independent holds still apply. Historically deleted bytes cannot be described as recovered. Legacy incomplete counters need human re-review; request-supplied test clocks are rejected. Owned tests must use the exact single-notice restore route, never fall back to the global runner.

Historical strike/counter setting keys do not override the fixed policy. `dmca.replacementGapDays` (14) still controls clean daily replacements.

Rehearsal: `aerobeat-vendor-aws/ops/dmca-rehearsal.mjs`.
- `--notice f.json` (the default mode) is a dry run, safe on production.
- `--rehearse` runs the whole flow live on throwaway accounts and playlists, then cleans up.

### Admin: settings, curation and stats

Admin accounts only. The game never calls these.

- **`GET /v1/admin/settings`**, **`PUT /v1/admin/settings`** `{changes: {…}, reason}`:
  server knobs, changed without a code release. Examples:
  `tiers.paid.dailyNewSongs` (12), `tiers.free.dailyNewSongs` (0), `daily.size` (4),
  `daily.minMinutes`/`daily.maxMinutes` (15/25), `daily.releaseHourUtc` (5),
  `daily.enabled`.
- **`GET /v1/admin/playlists`**: `{playlists: […]}`, every playlist in every status,
  with its `status`, `date`, review `log` and stored `checks`.
- **`POST /v1/admin/playlists`** `{id, title, theme, songs}`: save a draft. `id`,
  `title` and a non-empty `songs` list are required. A playlist can only be saved while
  it is `draft` or `changes_requested`. Returns the saved playlist.
- **`POST /v1/admin/playlists/:id/check`**: mechanical checks. Returns
  `{at, passed, results: [{rule, ok, detail?}]}` and stores the report on the playlist.
  Rules:
    - song count between `daily.minSongs` (3) and `daily.size` (4);
    - per song: chart ready with all 5 difficulties; **chart sanity** (notes end within
      the audio, no empty difficulty; added 2026-12-01); audio available at the source;
      nothing explicit; not used in a scheduled playlist within 12 weeks;
    - total length between `daily.minMinutes` and `daily.maxMinutes`;
    - no repeated artist;
    - tempo: BPM spread of at least 10, warm-up first (first song at or below the median
      BPM), hardest not last.
- **`POST /v1/admin/playlists/:id/status`** `{to, reason?, evidence?, date?}`: move a
  playlist through review. Returns the updated playlist. Allowed moves:

    | From | To |
    | :--- | :--- |
    | `draft` | `submitted` |
    | `submitted` | `approved`, `changes_requested` |
    | `changes_requested` | `submitted` |
    | `approved` | `derrick_pending`, `scheduled`, `rejected` |
    | `derrick_pending` | `scheduled`, `rejected` |
    | `scheduled` | `rejected` |

    `derrick_pending` is the hold while Derrick checks early batches. Submitting needs a
    passing check run by the submitter. Approving needs a different actor from the
    submitter, a passing check run by that approver, and `evidence` (the game end-to-end
    result). `changes_requested` and `rejected` need a `reason`. Scheduling needs a
    `date` (`YYYY-MM-DD`) that no other playlist holds; rejecting a scheduled playlist
    frees its date. Any other move is `400 invalid_request`.
- **`GET /v1/admin/calendar`**: `{today, bufferDays}`. `today` is the playlist day
  (it rolls over at `daily.releaseHourUtc`). `bufferDays` counts consecutive days from
  today that have a scheduled playlist, stopping at the first gap.
- **`GET /v1/admin/stats`**: `{window: "30d", events, athletes, byKind, byMode,
  byInput, top}`: 30-day event and athlete totals, counts by kind, mode and input, and
  the top 10 playlists and songs.

An admin can also read any playlist, released or not, with `GET /v1/playlists/:id`; the
admin view includes the review log.

### Admin: friends and referrals

Admin accounts only. Each needs a `reason` unless noted.

- **`GET /v1/admin/reports`**: `{reports: […]}`, newest first.
  **`POST /v1/admin/reports/:id`** `{status: "open" | "actioned" | "dismissed"}` (no
  reason): returns the report.
- **`POST /v1/admin/athletes/:subject/handle-reset`** `{reason}`: resets the handle to
  `athlete#<number>`. The old name stays reserved. `subject` is the athlete id.
- **`DELETE /v1/admin/athletes/:subject/social`** `{reason}`: removes the athlete's friends
  data (profile, code, handle, friendships, requests, blocks, summary, reactions) and opts
  their phone out of SMS. Unlike the athlete's own `DELETE /v1/friends/me`, the age band is
  removed too. Returns `{forgotten}`.
- **`POST /v1/admin/referrals/run`**: runs the referral job now. It also runs nightly
  (07:30 UTC), together with notification delivery. Returns
  `{checked, credited, reversed, voided}`.
- **`POST /v1/admin/referrals/:invitee/void`** `{reason}`: voids one referral and returns it.

Curation calls send `x-aerobeat-actor: curator` or `reviewer`. The process (agent
curator and reviewer, watchdog, a month ahead) is described in
`aerobeat-vendor-aws/ops/curation/README.md`.

## Error taxonomy

Every error response has this shape:

```json
{ "code": "quota_exhausted", "message": "...", "retryable": false }
```

`message` is written to be shown to an athlete. `retryable` says whether retrying the
same request unchanged could plausibly succeed — clients should use it rather than
matching on codes.

| Code | Status | Retryable | When |
| :--- | :--- | :--- | :--- |
| `invalid_request` | 400 | no | Malformed fields, unknown provider or mode, bad star ladder, unmatched route |
| `unauthenticated` | 401 | no | A signed-in route (picks, library, activity, rating, captures, prefs, friends, notify) called without a valid token; also an expired refresh token |
| `forbidden_tier` | 403 | no | Not included in the tier: free picking outside the daily, archive, For You, stats, rating history, trends, or a package download without an entitlement. Also a capture upload after the athlete opted out, and a non-admin on an admin route |
| `age_required` | 403 | no | A friends or notification route before the athlete answered the age step |
| `uploads_disabled` | 403 | no | My Music: adding a song after the account reached the copyright strike limit |
| `authorization_pending` | 400 | yes | Device sign-in: the code is not approved yet; keep polling |
| `slow_down` | 429 | yes | Device sign-in: polling too fast; wait 5 s longer |
| `expired_token` | 400 | no | Device sign-in: the device code expired or was already used |
| `quota_exhausted` | 429 | no | Today's new-song picks are used up |
| `rate_limited` | 429 | yes | Burst or hourly limit exceeded (YouTube), independent of the pick cap; also friends limits (lookups, requests, reactions, reports, SMS codes) |
| `provider_payload` | 422 | no | Provider archive readable but contents unusable |
| `archive_invalid` | 422 | no | Archive unreadable, corrupt, or contains unsafe paths |
| `unsupported_format` | 422 | no | Map or metadata version outside the supported set |
| `provider_not_found` | 404 | no | Provider has no such map |
| `provider_unavailable` | 502 | yes | Provider 5xx, timeout, or transport failure |
| `audio_unavailable` | 422 | no | Map exists but its audio cannot be obtained |
| `compute_unavailable` | 503 | yes | Temporary compute or package-readiness failure; retryable. Package-readiness timeouts do not queue generation |
| `generation_failed` | 500 | yes | Generator ran but output failed acceptance, including [chart sanity](#chart-sanity) |
| `input_stale` | 409 | no | Provider archive changed since charts were generated |
| `taken_down` | 410 | no | An admin removed the map; it is never regenerated |
| `version_unavailable` | 400 | no | Version not served, or tier does not allow new generation (legacy) |
| `audio_mismatch` | 422 | no | Client assembly: the athlete's audio is not the file the charts were made for |
| `internal` | 500 | yes | Unclassified failure; each occurrence is a bug |

### Why `audio_unavailable` is separate from `provider_payload`

A map that exists but whose audio cannot be decoded is a different situation for an
athlete than a map whose archive is structurally broken. AeroBeat intake resolves the
song audio path unconditionally, so an archive that declares no audio can never become
a playable package — but the athlete's next action differs, and collapsing the two codes
hides that.

### Why `compute_unavailable` does not mean "your chart is slightly worse"

Generation on CPU makes one attempt instead of three and lands measurably further from
the requested star value. The athlete cannot tell degraded output from a bad model, so
the service reports capacity pressure instead of quietly returning a worse chart. A
queued request that says so is honest; a chart that silently misses its difficulty is
not.

## Tiers

- **Guests and free athletes** play the daily playlist. They cannot pick other songs.
- **Paid athletes** (AeroBeat Premium) also get:
    - a personal library, adding up to 12 new songs a day (a server setting);
    - the full archive of AeroBeat playlists;
    - the **For You** group: Recommended, Popular and New To You.
- **Admins** have no cap and can use the admin routes.

| | Guest | Free | Paid | Admin |
| :--- | :--- | :--- | :--- | :--- |
| Today's daily playlist | yes | yes | yes | yes |
| Pick songs into a library (`POST /v1/picks`) | no | daily songs only | 12 new songs a day | no cap |
| Playlist archive | no | no | yes | yes |
| For You (`/v1/playlists/mine`) | no | no | yes | yes |
| Record activity, popular stats | no | activity only | yes | yes |
| Athlete rating and score (`/v1/rating`, claim) | browser only | yes | yes | yes |
| Rating history (`/v1/rating/history`) | no | no | yes | yes |
| Capture Data (unless opted out) | no | yes | yes | yes |
| Friends, feed, reactions, notifications | no | yes | yes | yes |
| Earn account achievements | no | yes | yes | yes |
| Equip earned reward themes | no | no | yes | yes |
| Publish own ghost (current valid/enabled Friends required) | no | yes | yes | yes |
| Discover/read another current friend's compatible ghost | no | no | yes | yes |
| List/read/withdraw own ghost after downgrade or Friends off | no | yes | yes | yes |
| Trends (`/v1/me/trends`) | no | no | yes | yes |
| Queue priority | n/a | normal | higher | highest |

The `dev` **role** is separate from the tier. It turns on `devMode` (developer settings
in the game) for any tier and grants no paid or admin access.

Replays and AeroBeat playlist songs never count against the cap. YouTube songs are an
experimental paid feature, limited to 10 per athlete per hour on top of a shared hourly
limit; the live API does not offer YouTube yet (it needs a home-network relay).

## Not yet implemented

As of 2026-12-01.

Historical December 1 live snapshot (not a deployment claim for the December 4 additions):
sign-in (email and Google),
tiers, roles and `devMode`, Stripe billing, picks and library, playlists and For You,
activity and stats, curation routes, the on-demand GPU worker, the ffmpeg.wasm browser
encoder, uploads and job status. Added 2026-12-01 and checked against the live API by
`aerobeat-vendor-aws/ops/e2e-rating-capture.sh` (19/19): song_play v2 and the athlete
rating routes, Capture Data and `captureOptOut`. Also added 2026-12-01 and live:
device-code sign-in, community totals (with the country floor and `regionOptOut`), and the
friends routes (age, profile, graph, summaries, feed, reactions, referrals, self-service
delete, activity v3, and notification settings with sending off), checked by
`aerobeat-vendor-aws/ops/e2e-friends.sh` (66/66).

Client library: `aerobeat-web-api` has `postPlay` (posts to `/v1/activity`, with the v2,
`punches` and `region` fields), `getRating`, `claimGuestRating`, `getRatingHistory` and
`RATING_KEYS`; Capture Data and `setCaptureOptOut`; and a `friends` and `notify` group
covering the friends and notification routes, including `friends.deleteAll()` and an SMS
start that sends the browser time zone.

Not yet: YouTube on the live API, batch upload, and parts of the game's own UI for
sign-in, billing, picks, playlists, activity, rating and capture. The game has no friends
UI yet and does not send the finished `playlist_play` event. Email and SMS are not sent (no
providers wired), and inbound SMS keywords (STOP, HELP) are not connected.

## Sources

December 4 additions: service `4690541`, `fd4b38f`, `90a4452`, `87ddd2b` (merged
`f299b19`); `src/domain/achievements.js`, `activity.js`, `ghosts.js`, `ghost-format.js`,
`src/api/handler.js` and README. Local HTTP coverage is in `test/achievements-http.test.js`
and `test/ghosts-http.test.js`. Dated operator evidence is recorded in vendor
`.plans/2026-12-03-achievements-deployment.md`,
`.plans/archive/2026-12-03-ghosts-deployment.md` and its installed-status follow-up.
No fresh deployment or live test was performed for this documentation pass.

- aerobeat-bsgen-service/src/api/handler.js
- aerobeat-bsgen-service/src/domain/activity.js
- aerobeat-bsgen-service/src/domain/rating.js
- aerobeat-bsgen-service/src/domain/athlete-rating.js
- aerobeat-bsgen-service/src/domain/accounts.js
- aerobeat-bsgen-service/src/domain/device-auth.js
- aerobeat-bsgen-service/src/domain/friends.js
- aerobeat-bsgen-service/src/domain/friend-graph.js
- aerobeat-bsgen-service/src/domain/friend-activity.js
- aerobeat-bsgen-service/src/domain/notify.js
- aerobeat-bsgen-service/src/domain/referrals.js
- aerobeat-bsgen-service/src/domain/playlists.js
- aerobeat-bsgen-service/src/domain/playlist-check.js
- aerobeat-bsgen-service/src/domain/chart-sanity.js
- aerobeat-bsgen-service/src/pipeline/generate.js
- aerobeat-bsgen-service/src/local/settings-picks.js
- aerobeat-bsgen-service/src/seams/accounts.js
- aerobeat-bsgen-service/test/rating-capture.test.js
- aerobeat-bsgen-service/README.md
- aerobeat-web-api/src/index.js
- aerobeat-web-api/README.md
- aerobeat-web-api/scripts/live-rating.mjs
- aerobeat-vendor-aws/src/lambda.js
- aerobeat-vendor-aws/src/index.js
- aerobeat-vendor-aws/ops/e2e-rating-capture.sh
- aerobeat-vendor-aws/ops/e2e-friends.sh
- aerobeat-vendor-aws/ops/converter-version
- aerobeat-vendor-aws/ops/deploy.sh
- aerobeat-vendor-aws/ops/guard-scheduled-packages.mjs
