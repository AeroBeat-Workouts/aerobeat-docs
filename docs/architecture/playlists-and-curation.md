# Playlists and curation

## Current direction — December 3, 2026

**New company-curated playlists are stopped. Existing scheduled originals keep serving unchanged.** The former 30-day refill target is no longer an instruction to generate, submit or schedule anything. A fleet restart, old timer, reviewer pass or historical approval does not lift this stop.

The Curator's final handoff records **61 original scheduled dates, December 2–January 31; 60 consecutive dates from December 3**. This is a dated owner-verified snapshot, not a fresh API count. A backend note about 20 playlists describes a delivered batch, not the entire calendar.

- Do not publish `daily-2027-01-28-celebration` (last verified `derrick_pending`). Keep the original January 28 Move Mix in place.
- Do not publish `daily-2026-12-29-celebration-revision` (last verified `submitted`, associated with `daily-2026-12-29-release`). Keep the scheduled December 29 original in place.
- Do not move dates, replace originals, replay old draft scripts or refill gaps. Existing celebration, title, date-move and atomic-replacement APIs are capabilities, not authorization.
- No deletion, unscheduling or archive date is authorized. Later retirement is **playlist metadata only**, to cookie's internal drive, after explicit direction and a small read-back check. No song/audio transfer is part of that archive.

The proposed shared song store is **canceled and not deployed**. Do not merge or activate its held branches, shared BeatSaver delivery or cross-athlete private-audio deduplication. BeatSaver playback continues to fetch from BeatSaver. Private My Music uploads, ordinary application-data backups and an internal research corpus are distinct; cancellation is not an instruction to delete them or a claim that all audio has been deleted.

## Playlist of the Day validation requirement — December 14, 2026

**No song may fail or skip.** Before publication, each daily playlist must pass complete playback across Flow, Boxing and Mixed; turns off, 90° and 360°; knees off and on; and all five difficulties. For a four-song playlist, that is **90 complete start-to-Results runs and 360 song checks per date**. Preview, a successful start, internal package checks and skipped songs do not earn completion credit. Missing or held combinations stay in the required total; they are not exemptions.

Check the actual selected chart package and audio for every combination as well. Missing or incorrect selections, fallback, conversion failures and audio decode failures must be reported, not treated as a pass. Package validation supports the playback check; it cannot replace it.

Track scheduled playlists, reconciled published history and per-combination results in JSON. Each result must identify the playlist/date, song slot/map, mode, difficulty, turns, knees, tested build, device, outcome, time and evidence. Keep results from different builds separate. Distinguish a flat browser or emulated headset from a physical Quest; emulator success is not physical-headset acceptance. Complete four-song runs may be distributed across assigned fleet test slots.

**This is a requirement, not a claim that every playlist is already verified or that the full publication gate is installed.** The service's working `ops/potd/coverage.json` covers calendar records from December 2 through January 31; published-history reconciliation remains open. A scheduled date or a JSON row alone proves neither publication nor playback. This validation work does not restart company curation, authorize held changes or lift the restrictions above.

Authority: Derrick decision, December 14, 2026 (Pico Coordinator record). The service records the approved coverage/publication checks and complete-playthrough rule in its [prebake plan](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/6eb0784/.plans/2026-12-10-beatsaver-spark-prebake.md#L43-L48). The [working coverage table](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/6eb0784/ops/potd/coverage.json) is source evidence, not an installed tracker or publication proof.

## January 1 — New Year Daily and exact-build coverage

This update covers events after December 31 **3:40 PM ET** through January 1, 2027 **3:40 PM ET**. These are attributed owner records and read-only counts, not fresh gameplay, API or account checks by this docs pass. Curation stays stopped; scheduled originals and held replacements remain unchanged.

### New Year, New You: 20 of 90 workouts on one build

The scheduled JSON still contains **61 dates, December 2–January 31**, each with four ordered map IDs. January 1 is `daily-2027-01-01`, order **`318f → 271dc → 7f35 → 6366`**. The owner reports all **20 assigned workouts / 80 ordered song checks** passed without reruns from **12:00:49–5:35 AM ET** on `integration-CFs4rMSq.js`, Game `424ab4a2`, UI `8a7e4be`. All 20 Results screens were inspected: New Year, New You, four songs, **16:03**. Each of five difficulties passed Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. Test account 2 used Chip slot 1 with IWER, an emulated headset, not physical Quest.

**No song may fail or skip.** Grouping the coverage rows by exact build, playlist/date, mode, difficulty, turns, knees, hardware, run type and journey, and requiring slots 1–4 to match the scheduled maps with pass/complete evidence, gives:

| Tested build and device | Complete runs / required | Song checks / required | January 1 scope |
| :--- | :--- | :--- | :--- |
| `integration-CFs4rMSq.js`, Chip IWER | **20/5,490** | **80/21,960** | Four assigned recipes at all five difficulties; **20/90** for this date |

Every exact build independently requires **3 modes × 3 turn settings × 2 knees settings × 5 difficulties = 90 runs per date**; **61 × 90 = 5,490 complete ordered four-song start-to-Results runs / 21,960 song checks**. This build lacks completion evidence for **5,470 required runs / 21,880 checks**, including 70 of January 1's 90 recipes. Missing and held combinations stay required. No date is fully verified. Do not pool builds, devices, accounts or playback types, transfer earlier credit to later Latest, or count emulator success as physical Quest acceptance.

The JSON contains **1,151 evidence rows across multiple builds: 1,144 pass/complete, six fail/incomplete and one skip/incomplete**, up by **80 passing rows** since December 31. The calendar and all 1,071 older evidence rows are unchanged. The top-level RC build does not override individual row builds. Historical exact-build/device totals remain unchanged, including December 31's `CdaAhEQP`, December 30's `Ch4GcN3m` and December 29's `CsbG4KRA`, each **20/5,490 runs / 80/21,960 checks**. Retain failed, skipped and incomplete attempts; later passes neither erase them nor shrink the denominator. Physical Quest acceptance, published-history reconciliation and installed full publication enforcement remain open.

The service initially described first-song package retries in Easy, Hard, Expert and ExpertPlus Boxing. The publisher's **6:02 AM ET** inspection instead leaves the classification open: failed `318f` requests preceded selected Boxing success by **1.69–2.05 seconds**, but the logs lack selector and browser reason. A canceled Preview download is suspected, not a confirmed retry or selected-package failure; no retryable HTTP 503 was observed. All 20 Boxing songs passed. Runner `d6b1a98` adds diagnostics for the next scheduled Daily, not evidence that it has run. Retain the request failures without relabeling them as four failed or skipped songs. All **80 `song_play` writes returned HTTP 201**; saved account history was **not read back**. Accepted writes, completed playback and verified saved history remain separate. All account 2 sessions ended server-side on December 31 at **11:15 PM ET**; every later sign-out was verified. Coverage rows have no account field: account 2 attribution comes from the owner record, not an inferred cross-account aggregate.

### Actual overnight outcomes, not estimates or package credit

The publisher's explicit **5:39 AM ET** Daily-done record confirms completion and freeze release at **5:35 AM ET**, with the next block at **11:00 PM ET**. The earlier **5:40 AM ET** estimate is not the clearance evidence. The new owner procedure adds a live-site Guest check just after midnight and a Daily-done marker after the explicit note, with the next conversion batch waiting for the marker. The service record describes that procedure, not proof the marker was written. The separate **12:00 AM ET** live-site Guest check, Game `577398238`, inspected setup and the Daily tile only, not playback or sign-in; it earns no matrix credit.

The scheduled ledger passed at **4:40 AM ET**: **146,706 eligible = 27,697 ready bases + 118,854 remaining + 155 failed**. Remaining includes **8,102 queued or running**, with no popular songs missing. **25,232 bases await 1.2.15 variants, including 46 unresolved**. Ready and the same-target variant backlog each rose by **2,156**. Inventory is not selected-package completion, conversion-order proof, publication or playback; the December 13 and 17 holds remain unchanged. No new live-playback evidence closes the tempo-repair gaps for `5a7c`, `6f60` or `33321`. See [January 1 service evidence and limits](generated-chart-service-api.md#january-1-new-year-daily-passed-retries-and-inventory-remain-separate).

Source attribution: frozen service plan January 1 section lines 5–29, SHA-256 `004e301e28af4ff32123df3f33dfca97639723a91e7845f01ca9e92fa115fa5e`; coverage calendar lines 4–64 and January 1 evidence lines 67–146, SHA-256 `c8eefd80b0f709a33b0d0e5f1063e63360fd87589adc4fcfaaf932a58f065a09`. The linked service update pins actual ledger line 1 and frozen publisher lines 81–83 and 93. These identify inspected artifacts, not public or installed validation by this docs pass.

## December 31 — Countdown Party and the overnight Daily schedule

This update covers events after December 30 **3:40 PM ET** through frozen December 31 **3:40 PM ET**. These are attributed owner records and read-only counts, not fresh gameplay, API or account checks by this docs pass. Curation stays stopped; scheduled originals and held replacements remain unchanged.

### Countdown Party: 20 of 90 workouts on one build

The scheduled JSON still contains **61 dates, December 2–January 31**, each with four ordered map IDs. December 31 is `daily-2026-12-31`, order **`4e81 → 7b68 → 5d8d → 75f`**. By **5:36 AM ET**, the owner reports all **20 assigned workouts / 80 ordered song checks** passed without reruns on `integration-CdaAhEQP.js`, Game `f6494100a`, UI `fa5e2a09f`. All 20 Results screens were inspected: Countdown Party, four songs, **16:07**. Each of five difficulties passed Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. Test account 2 used Chip slot 1 with IWER, an emulated headset, not physical Quest.

**No song may fail or skip.** Grouping the frozen coverage rows by exact build, playlist/date, mode, difficulty, turns, knees, hardware, run type and journey, and requiring slots 1–4 to match the scheduled maps with pass/complete evidence, gives:

| Tested build and device | Complete runs / required | Song checks / required | December 31 scope |
| :--- | :--- | :--- | :--- |
| `integration-CdaAhEQP.js`, Chip IWER | **20/5,490** | **80/21,960** | Four assigned recipes at all five difficulties; **20/90** for this date |

Every exact build independently requires **3 modes × 3 turn settings × 2 knees settings × 5 difficulties = 90 runs per date**; **61 × 90 = 5,490 complete ordered four-song start-to-Results runs / 21,960 song checks**. This build lacks completion evidence for **5,470 required runs / 21,880 checks**, including 70 of December 31's 90 recipes. Missing and held combinations stay required. No date is fully verified. Do not pool builds, devices, accounts or playback types, transfer earlier credit to later Latest, or count emulator success as physical Quest acceptance.

The JSON contains **1,071 evidence rows across multiple builds: 1,064 pass/complete, six fail/incomplete and one skip/incomplete**, up by **80 passing rows** since December 30. The calendar and all 991 older evidence rows are unchanged. The top-level RC build does not override individual row builds. Historical exact-build/device totals remain unchanged, including December 30's `Ch4GcN3m`, December 29's `CsbG4KRA` and December 28's `Bf3EcSNb`, each **20/5,490 runs / 80/21,960 checks**. Retain failed, skipped and incomplete attempts; later passes neither erase them nor shrink the denominator. Physical Quest acceptance, published-history reconciliation and installed full publication enforcement remain open.

All **80 `song_play` writes returned HTTP 201**; saved account history was **not read back**. Accepted writes, completed playback and verified saved history remain separate. All account 2 sessions ended server-side on December 30 at **11:16 PM ET**; every later sign-out was verified. The JSON rows do not carry an account field: account 2 attribution comes from the owner record, not an inferred cross-account aggregate.

### Overnight timing and repaired packages do not widen authority

The source owner records nightly preparation at **11:25 PM ET**, starting only after the API serves the new date, with an estimated **5:40 AM ET** finish. The default release at **05:00 UTC** is midnight ET in standard time and **1:00 AM ET** during daylight saving. Sign-in checks before release must use the date then live. Installs, API deploys, live-song repairs and heavy Chip work wait for the explicit Daily-done note; an estimate does not release the hold. This is attributed operating policy, not action authority for this docs pass.

The scheduled ledger passed at **4:40 AM ET**: **146,654 eligible = 25,541 ready bases + 120,958 remaining + 155 failed**. Remaining includes **7,766 queued or running**, with no popular songs missing. **23,076 bases await 1.2.15 variants, including 46 unresolved**. Ready and the same-target variant backlog each rose by **2,991**. Inventory is not selected-package completion, conversion-order proof, publication or playback; the December 13 and 17 holds remain unchanged.

The owner reports new tempo-repaired packages serving for `5a7c` (January 13), `6f60` (January 14) and `33321` (January 31), but **no live playback since the December 30 repairs**. Do not award Daily credit for package delivery. See [December 31 service evidence and limits](generated-chart-service-api.md#december-31-overnight-daily-passed-ledger-and-repair-evidence-stay-separate).

Source attribution: frozen service plan lines 5–31, SHA-256 `4e6390f1e895cfb452c6c2c8d59e74af8df3b10ef72ea881e785bf21349af5cd`; frozen coverage JSON SHA-256 `50c3406e43afb6aaa18bb0c6945c80195b9faedc2cb4fe6ac0ed8b09a8236a5e` (calendar lines 4–64, December 31 evidence lines 67–146). These identify inspected artifacts, not public or installed validation by this docs pass.

## December 30 — Party Prep and first scheduled ledger success after the fix

This update covers events after December 29 **3:40 PM ET** through frozen December 30 **3:40 PM ET**. These are attributed owner records and read-only counts, not fresh gameplay, API or account checks by this docs pass. Curation stays stopped; scheduled originals and held replacements remain unchanged.

### Party Prep: 20 of 90 workouts on one build

The scheduled JSON contains **61 dates, December 2–January 31**, each with four ordered map IDs. December 30 is `daily-2026-12-30`, order **`5d1f → 3694 → 6d63 → 348`**. The owner reports all **20 assigned workouts / 80 ordered song checks** passed by **10:22 AM ET** on `integration-Ch4GcN3m.js`, Game `eeafad5b5`, UI `fe59eb3`. All 20 Results screens were inspected: Party Prep, four songs, **15:58**. Each of five difficulties passed Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. These used test account 2 on Chip slot 1 with IWER, an emulated headset, not physical Quest.

**No song may fail or skip.** Grouping the frozen coverage rows by exact build, playlist/date, mode, difficulty, turns, knees, hardware, run type and journey, and requiring slots 1–4 to match the scheduled maps with pass/complete evidence, gives:

| Tested build and device | Complete runs / required | Song checks / required | December 30 scope |
| :--- | :--- | :--- | :--- |
| `integration-Ch4GcN3m.js`, Chip IWER | **20/5,490** | **80/21,960** | Four assigned recipes at all five difficulties; **20/90** for this date |

Each exact build independently requires **3 modes × 3 turn settings × 2 knees settings × 5 difficulties = 90 runs per date**; **61 × 90 = 5,490 complete ordered four-song start-to-Results runs / 21,960 song checks**. This build lacks completion evidence for **5,470 required runs / 21,880 checks**, including 70 of December 30's 90 recipes. Missing and held combinations stay required. No date is fully verified. Do not pool builds or devices, count emulator results as physical Quest acceptance or transfer earlier credit to later Latest.

The JSON contains **991 evidence rows across multiple builds: 984 pass/complete, six fail/incomplete and one skip/incomplete**, up by **80 passing rows** since December 29. Its top-level RC build does not override individual row builds. Historical exact-build/device totals remain unchanged, including December 29's `CsbG4KRA` and December 28's `Bf3EcSNb`, each **20/5,490 runs / 80/21,960 checks**, and RC 0.1.10's **39/5,490 runs / 156/21,960 checks**. These are not a pooled total. Physical Quest acceptance, published-history reconciliation and installed full publication enforcement remain open.

Easy Boxing, Mixed and Mixed 90° first failed **before any song loaded** because the runner waited for setup after saved headset calibration opened Home. Fix `d7d88c8` accepts Home in VR; song checks are unchanged. The failed attempts remain in Easy run `a`, outside the successful JSON rows, and earn no credit. They are not additional entries in the JSON's six historical failed rows. Retain failed, skipped and incomplete attempts; later passes do not erase them or shrink the denominator.

All **80 successful `song_play` writes returned HTTP 201**, but saved account history was **not read back**. Accepted writes, complete playback and verified saved history are separate claims. All account 2 sessions ended server-side at **4:09 AM ET**; every later sign-out was verified. The publisher explicitly confirmed Daily completion at **10:22 AM ET** in its **10:25 AM ET** record; the earlier **10:30 AM ET** estimate is not clearance evidence.

### Scheduled ledger success is not playback or publication credit

The December 30 ledger job passed at **4:40 AM ET**, the first actual scheduled success after December 29's owned-copy fix `e1b1fad`. This resolves the pending verification, not December 29's failed full job. **146,616 eligible = 22,550 ready bases + 123,911 remaining + 155 failed**. Remaining includes **10,759 queued or running**, with no popular songs missing. **20,085 bases await 1.2.15 variants, including 46 unresolved**. Ready and the same-target variant backlog each rose by **2,325** since December 29. Inventory counts are not selected-package completion, conversion-order proof, publication or playback; the December 13 and 17 holds remain unchanged, with no repair approval.

Later installed History/Bookmarks checks are not readback of these Daily writes. Signed silent Boxing grades and silent emulated-VR turn checks add no full-run credit. Latest subsequently advanced to Game `fbb6a9afe` / UI `91dbfc872`, entry `D6S0ch0P`; the later `DODbb2dG` package remained staged and held at **3:28 PM ET**. Neither inherits `Ch4GcN3m` coverage. See [December 30 service evidence and client limits](generated-chart-service-api.md#december-30-scheduled-ledger-repair-verified-party-prep-passed-on-one-build).

Source attribution: frozen service plan SHA-256 `8cc23f31fc3b296a9797ed4f1810003e033d5cbc13796c431b908ec08db7038d`; frozen coverage JSON SHA-256 `e07ce0e14589f941bb329d3ad1441a8ad87fa8f9428a055c41fef9241359bd7f`. The linked service update pins the separate frozen publisher record. These identify inspected artifacts, not public or installed validation by this docs pass.

## December 29 — one-build Daily playback and manually repaired ledger

This update covers events after December 28 **3:40 PM ET** through frozen December 29 **3:40 PM ET**. These are attributed owner records and read-only counts, not fresh gameplay, API or account checks by this docs pass. Curation stays stopped; the scheduled December 29 original remains unchanged, not its held celebration revision.

### Hero of Time: 20 of 90 workouts on one build

The actual scheduled ledger contains **61 dates, December 2–January 31**, each with four ordered map IDs. December 29 is `daily-2026-12-29-release`, order **`c7b2 → 11d08 → e7c1 → 1bf76`**. The owner reports all **20 assigned workouts / 80 ordered song checks** passed on `integration-CsbG4KRA.js`, Game `31b8e2e68`, by **9:56 AM ET**. All 20 Results screens were inspected: Hero of Time, four songs, **15:49**. Each of five difficulties covered Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. Test account 2 ran on Chip with an emulated headset, not physical Quest.

**No song may fail or skip.** Grouping the frozen coverage rows by exact build, playlist/date, mode, difficulty, turns, knees, device, run type and journey, and requiring slots 1–4 to match all four scheduled maps with pass/complete evidence, gives:

| Tested build and device | Complete runs / required | Song checks / required | December 29 scope |
| :--- | :--- | :--- | :--- |
| `integration-CsbG4KRA.js`, Chip emulated headset | **20/5,490** | **80/21,960** | Four assigned recipes at all five difficulties; **20/90** for this date |

Every exact build independently requires **3 modes × 3 turn settings × 2 knees settings × 5 difficulties = 90 runs per date**; **61 × 90 = 5,490 complete ordered four-song start-to-Results runs / 21,960 song checks**. This build is missing completion evidence for **5,470 required runs / 21,880 checks**, including 70 of December 29's 90 recipes. Keep missing and held combinations required. No date is fully verified. Do not pool builds or devices, transfer earlier credit to later Latest, or count emulator results as physical Quest acceptance.

The JSON contains **911 evidence rows across multiple builds: 904 pass/complete, six fail/incomplete and one skip/incomplete**, up by **80 passing rows** since December 28. Its top-level RC build does not override individual row builds. Earlier exact-build/device evidence remains historical and unchanged, including December 28's Chip build **20/5,490 runs / 80/21,960 checks** and RC 0.1.10's **39/5,490 runs / 156/21,960 checks**. These are not a pooled total. Retain failed, skipped, incomplete and missing evidence; physical Quest acceptance, published-history reconciliation and installed full publication enforcement remain open.

The first Easy attempt at **4:23 AM ET** failed all four workouts at song 1 because the runner expected the old song-length measurement. It left four playlist starts and no song plays, and is **not represented as four successful runs or added to the JSON's six historical failed rows**. Retain this owner-recorded failure alongside the JSON; the corrected runner's later passes do not erase it. All **80 successful `song_play` writes returned HTTP 201**, but saved account history was **not read back**. Accepted writes, complete playback and verified saved history remain separate.

### Explicit Daily end, not estimated clearance

The publisher's **10:10 AM ET** record explicitly reports Daily owner completion at **9:56 AM ET**, all 20 workouts passed, account 2 signed out and Chip slot 1 free. That owner completion ends the Daily hold; the earlier **10:30 AM ET estimate does not**. The server-side **4:12 AM ET** sign-out retired December 28's lost account 2 session; every sign-out after the separate **4:22 AM ET** button-check cleanup was verified. Account 3's later transition-hold release is a different event, not the Daily release.

### Scheduled count failure and later packages are not matrix credit

The December 29 **4:00 AM ET** ledger job failed at the count step after borrowed AWS packages disappeared. Fix `e1b1fad` provides an owned copy; the **5:09:07 AM ET** ledger is a manual count-step rerun, not successful completion of the full scheduled job. **The next scheduled run is the first full timed verification of this repair.** After one takedown: **146,508 eligible = 20,225 ready bases + 126,128 remaining + 155 failed**. Remaining is **113,045 missing + 13,083 queued or running**, with no popular maps missing. At **1.2.15**, regeneration needs **17,760 bases = 17,714 analyzed + 46 unresolved**. Inventory is not selected-package completion, conversion-order proof, publication or playback; the December 13 and 17 holds remain unchanged.

Chip's separate silent-read investigation and the publisher's internal-storage reproduction bound the inspected package comparisons, not new gameplay acceptance. Later installed history/bookmark checks do not read back these Daily writes. Latest `BL5NeCJS` at **3:28 PM ET** inherits no `CsbG4KRA` credit. See [December 29 service evidence and limits](generated-chart-service-api.md#december-29-scheduled-count-failed-one-build-daily-playback-passed).

Source attribution: frozen service plan and coverage at local pin `917e58e668ff219d70c03dbb443bf9633664d679`. Plan SHA-256 `f8020648b39356fad749a967cc1816f6032eed83028064ca8c75e07cb2249050`; coverage SHA-256 `82a174f53482fa82ee287567c912adf420b6ef751944b918a35af9de370b372d`. The linked service update separately pins the actual local ledger, daily script and publisher record. These identify inspected artifacts, not public or installed validation by this docs pass.

## December 28 — one-build Daily playback and successful timed ledger

This update covers events after December 27 **3:40 PM ET** through frozen December 28 **3:40 PM ET**. These are attributed owner records and read-only counts, not fresh gameplay, API or account checks by this docs pass. Curation stays stopped; scheduled originals and held replacements remain unchanged.

### Neon Coast Drive: 20 of 90 workouts on one build

The owner reports all **20 assigned workouts / 80 ordered song checks** passed on `integration-Bf3EcSNb.js`, Game `55c8ef085`, with all 20 Results screens inspected by **10:40 AM ET**: Neon Coast Drive, four songs, **15:43**, order **`31ad → 22e1 → 48a7 → 127ae`**. Each of five difficulties passed Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. These used test account 2 and an emulated headset on Chip, not physical Quest.

**No song may fail or skip.** Grouping raw coverage by exact build, playlist/date, recipe, device and journey, and requiring all four matching scheduled slots to pass completely, gives:

| Tested build | Complete runs / required | Song checks / required | December 28 scope |
| :--- | :--- | :--- | :--- |
| `integration-Bf3EcSNb.js` | **20/5,490** | **80/21,960** | Four assigned recipes at all five difficulties; **20/90** for this date |

Every exact build independently requires **61 dates × 90 = 5,490 complete ordered four-song start-to-Results runs / 21,960 song checks**. No date is fully verified. Do not pool builds or transfer earlier credit to later Latest.

The JSON contains **831 evidence rows across multiple builds: 824 pass/complete, six fail/incomplete and one skip/incomplete**, up by **80 passing rows** since December 27. Its top-level RC build does not override individual row builds. Earlier exact-build totals remain unchanged, including the [four December 27 builds](#december-27-repaired-ledger-and-four-build-daily-playback) and RC 0.1.10's **39/5,490 runs / 156/21,960 checks**. Retain failed, skipped and incomplete evidence; missing or held combinations stay required. Physical Quest acceptance, published-history reconciliation and installed full publication enforcement remain open.

The service accepted all **80 `song_play` writes with HTTP 201**; saved account history was **not read back**. Accepted writes, completed playback and verified saved history are different claims. The interrupted Normal Boxing attempt earned no completion credit; its full rerun passed. Chip's USB fault and the potentially unrevoked lost account session are separate operational caveats, not grounds to erase the interruption or reduce coverage requirements. See [December 28 service evidence and limits](generated-chart-service-api.md#december-28-full-timed-ledger-passed-playback-and-timing-remain-bounded).

### Ledger success and repaired-song measurements are not matrix credit

The December 28 **4:00 AM ET** job completed automatically in **39 minutes**, the first full timed success after `d506a8b7`. This resolves the prior pending verification, not December 27's failed full run. **146,391 eligible = 18,986 ready bases + 127,250 remaining + 155 failed**; remaining includes **7,860 queued or running**, with no popular maps missing. **16,511 converted songs await variants at 1.2.15**. Ready rose by **2,154** and the same-target variant backlog by **1,308** since December 27. Inventory counts prove neither selected-package completion, conversion order nor playback, and do not lift the December 13 or 17 holds or authorize repairs.

Five repaired-song Guest Search → Results checks on `integration-CosVPlMQ.js` covered **5/207 songs, Flow Expert off/off only**, not this Daily matrix. Timing was **measured, not heard**: first/last notes matched Backend3 within 1 ms; the plain loudness check passed 23/25 parts within 10 ms, with the first part of `97eb` and last part of `96aa` ambiguous. The above-5-kHz follow-up passed all parts for those two songs but does not erase the original ambiguity or prove listening/physical-device acceptance. The separate cover replay on `integration-CfBZcxfX.js` likewise adds no Daily credit.

Source attribution: service plan and coverage at local pin `14b41995d88c5a0bcf5596c9d0896ed764e9a53a`, plan through December 28 **12:03 PM ET**. Plan SHA-256 `a4ced219a353c92a8c36ac26b68d0782af3f16f553e758931542ad7b070a2e06`; coverage SHA-256 `1048c458ec20ca400d0e1c1f6aa800452cf5d04f18461e853629ca30e1cd5fbc`. These identify inspected sources, not new public or installed validation by this docs pass.

## December 27 — repaired ledger and four-build Daily playback

This update covers events after December 26 **3:40 PM ET** through frozen December 27 **3:40 PM ET**. These are attributed owner records and read-only source counts, not fresh gameplay, API or account checks by this docs pass. Curation stays stopped; scheduled originals and held replacements remain unchanged.

### Grand Prix Sprint: 20 assigned workouts, not 20 on every build

The owner reports all **20 assigned workouts / 80 songs** passed in scheduled order **`ae82 → 164b0 → 1abd3 → 3b190`**, with all 20 Results screens inspected: Grand Prix Sprint, four songs, **15:02**. Easy, Normal and Hard ran on Spark B; Expert and ExpertPlus ran on Chip. Each difficulty covered Flow, Boxing and Mixed with turns/knees off, plus Mixed 90° with knees on. These used test account 2 and emulated headsets, not physical Quest.

**No song may fail or skip.** Grouping the coverage JSON by exact build, playlist/date, recipe, device and journey, and requiring all four matching scheduled slots to pass completely, gives the following separate totals. Every build independently requires **61 dates × 90 = 5,490 complete ordered four-song start-to-Results runs / 21,960 song checks**:

| Tested build | Complete runs / required | Song checks / required | December 27 scope |
| :--- | :--- | :--- | :--- |
| `integration-DzUbiRsC.js` | **13/5,490** | **52/21,960** | All four Easy, Normal and Hard recipes; Expert Flow off/off |
| `integration-ButtjGd2.js` | **1/5,490** | **4/21,960** | Expert Boxing off/off |
| `integration-CkWnUKbb.js` | **4/5,490** | **16/21,960** | Expert Mixed off/off and Mixed 90° knees on; ExpertPlus Flow and Boxing off/off |
| `integration-DSpinjqI.js` | **2/5,490** | **8/21,960** | ExpertPlus Mixed off/off and Mixed 90° knees on |

These are **20 of the date's 90 recipes across four builds**, not 20 on each build or a fully verified date. Do not pool builds or transfer credit to later Latest. The runner's first Expert Mixed 90° attempt stopped before play while waiting for calibration the game had already restored; fix `9fc09709` accepts either state. ExpertPlus Mixed stopped three times before play at load 5.7, above the unchanged 5.6 limit, then passed after competing work paused. Stopped attempts do not earn playback credit or remove required combinations.

The service accepted all **80 `song_play` records with HTTP 201**; saved account history was **not read back**. Accepted writes, completed playback and verified saved history remain separate. Physical Quest acceptance, published-history reconciliation and installed full publication enforcement remain open.

### December 26 follow-through stays on its own builds

The later Expert checkpoint confirms all four Results screens inspected. Flow `zD01UR` was already counted on `integration-DCFUh1-K.js`; do not count it twice. The additional three Expert and four ExpertPlus runs are:

| Tested build | Complete runs / required | Song checks / required | Additional December 26 scope |
| :--- | :--- | :--- | :--- |
| `integration-tHogg2ub.js` | **1/5,490** | **4/21,960** | Expert Boxing off/off |
| `integration-DuY9Xsfq.js` | **2/5,490** | **8/21,960** | Expert Mixed off/off and Mixed 90° knees on |
| `integration-4VYWsW8n.js` | **2/5,490** | **8/21,960** | ExpertPlus Flow and Boxing off/off |
| `integration-1VxBbRDA.js` | **2/5,490** | **8/21,960** | ExpertPlus Mixed off/off and Mixed 90° knees on |

Expert Mixed 90° first stalled before any song at **4:16 PM ET**, then passed in a fresh session; the cause remains unknown. ExpertPlus build guards stopped earlier Mixed launches before loading, not during playback. The two difficulty batches each accepted **16 `song_play` writes at HTTP 201**, without account-history readback. Sign-out was verified after successful workouts. Together with the earlier records, December 26 passed the four assigned recipes at all five difficulties, **across seven exact builds**, not its full matrix on one build.

The JSON now contains **751 evidence rows across multiple builds: 744 pass/complete, six fail/incomplete and one skip/incomplete**, up by **108 passing rows**: 28 additional December 26 checks and 80 December 27 checks. Its top-level RC build does not override row builds. Earlier exact-build totals in the [December 26 table](#december-26-copy-free-ledger-and-current-date-playback) and [December 25 table](#december-25-reporting-switch-and-eight-separate-live-builds) remain unchanged, including RC 0.1.10's **39/5,490 runs / 156/21,960 checks**. Retain every failed, skipped, held and missing row or required combination; no later retry erases a failure or reduces a denominator. No date is fully verified.

### Guest phone and repaired inventory are not Daily credit

The December 26 **7:37 PM ET** Guest run reached Wild Ride Results on `integration-B1vbviKj.js`, journey `5AI2w6`: Flow Easy off/off, four songs in order, **15:44**, no page errors. It was an **850×390 emulated phone with a simulated webcam**, using two actual still frames, not a real phone or live camera feed, and earns **no Daily coverage credit**. One readiness POST was blocked. Touch and Mouse only browse menus; Webcam is required to start. Earlier test setup/checker stops are not extra passes.

The December 27 scheduled ledger refreshed the catalog but **failed at 4:36 AM ET** on AWS libraries borrowed from a removed checkout. Fix `d506a8b7` supplies an owned package manifest/lockfile; fresh checkouts need `npm ci` under `ops/spark-prebake/`. The **7:33:55 AM ET** repaired ledger combines the morning catalog with a second-half rerun: **146,341 eligible = 16,832 ready bases + 129,354 remaining + 155 failed**. Remaining is **121,355 missing + 7,999 queued or running**, with no popular maps missing. At **1.2.15**, regeneration needs **15,203 bases = 15,157 analyzed + 46 unresolved**. Ready rose by **2,589** and same-target regeneration by **2,313** since December 26. The December 28 **4:00 AM ET** job remains the first full timed verification of the repair; do not call December 27 a successful full scheduled run. Inventory is not selected-package completion, conversion order, repair approval, publication or playback credit; the December 13 and 17 holds remain.

The publisher's installed Library/Radio controls, synthetic Song Personal history and short silent client checks do not close the real-account readback or Daily matrix gaps above. Later builds inherit no credit. See [December 27 service and client limits](generated-chart-service-api.md#december-27-repaired-ledger-is-not-a-successful-full-scheduled-run).

Source attribution: service plan and coverage at local pin `baf0f7ad3d8f5fbd070e3d15dfc4a9ca142041ad`. Plan SHA-256 `94c77ca5ce4e8c71c48b93e4d24761aed8a8d832369f7261394a9e8a04e9fda3`; coverage SHA-256 `4617c282f19555ed29bafd3e17a5d4e683905bcda79ddea8e73115da0c4a1c54`. The linked service update separately pins the repaired ledger, daily script and publisher record. These identify inspected sources, not new public or installed validation by this docs pass.

## December 26 — copy-free ledger and current-date playback

This update covers events after December 25 **3:40 PM ET** through frozen December 26 **3:40 PM ET**. These are attributed owner records and read-only JSON counts, not fresh gameplay, API or account checks by this docs pass. Curation stays stopped; scheduled originals and held replacements remain unchanged.

### Wild Ride: three exact builds, not complete matrix coverage

The December 26 daily completed in scheduled order **`195f → 10377 → affa → 4e6f`**. The owner reports 12 inspected Results screens across Easy, Normal and Hard: Wild Ride, four songs, **15:44**, test account 2 with IWER on Cookie. Each difficulty covered Flow, Boxing and Mixed off/off, plus Mixed 90° with knees on. These are live emulated-headset runs, not physical Quest acceptance.

**No song may fail or skip.** Grouping the actual coverage JSON by exact build, playlist, recipe, device and journey, and requiring all four matching scheduled slots to pass completely, gives these current-date totals. Every build independently requires **61 dates × 90 = 5,490 complete start-to-Results runs / 21,960 ordered song checks**:

| Tested build | Complete runs / required | Song checks / required | December 26 scope |
| :--- | :--- | :--- | :--- |
| `integration-l5MnSABB.js` | **2/5,490** | **8/21,960** | Easy Flow and Boxing off/off |
| `integration-DMTsAWj4.js` | **6/5,490** | **24/21,960** | Easy Mixed off/off and Mixed 90° knees on; all four Normal recipes |
| `integration-DCFUh1-K.js` | **5/5,490** | **20/21,960** | All four Hard recipes; Expert Flow off/off only |

Easy ran **4:01–5:09 AM ET**; Latest changed at **4:24 AM ET**, so neither Easy build covers all four recipes. Normal ran **5:15–6:22 AM ET**, Hard **6:44–7:51 AM ET**; each has its four recipes on one exact build. The additional Expert Flow journey `zD01UR` ran **9:51–10:07 AM ET**. Its inspected artifact records four ordered completed tracks at normal speed, Results and no error. It is JSON/journey evidence for one Expert run, not all Expert recipes or a new owner assertion of visual Results review. No Expert write totals are inferred.

The JSON contains **643 evidence rows across multiple builds: 636 pass/complete, six fail/incomplete and one skip/incomplete**, up by **52 passing rows**. It is not 643 passing checks on one build. Its top-level RC build does not override individual row builds. Earlier build totals in the [December 25 table](#december-25-reporting-switch-and-eight-separate-live-builds) remain unchanged, including RC 0.1.10's **39/5,490 runs / 156/21,960 checks**. Do not pool historical builds, these three builds or offline checks, or transfer credit to newer Latest. Every failed, skipped, missing or held combination stays required. No date is fully verified. Physical Quest acceptance, published-history reconciliation and installed full publication enforcement remain open.

The owner records **48 `song_play` writes accepted with HTTP 201** across Easy, Normal and Hard; saved account history was **not read back**. App and hosted sign-out were verified for those sessions. Playback, accepted writes and verified saved history are distinct. No additional Expert, playlist-write or pick totals are established here. See [December 26 service evidence and client limits](generated-chart-service-api.md#december-26-first-copy-free-ledger-completed-live-evidence-stays-build-specific).

### Scheduled ledger actually completed without the Spark B copy

The automatic routine finished December 26 at **4:39 AM ET**, exit 0: the first actual run without the Spark B copy, not just the prior plan. The local ledger is timestamped **4:39:08 AM ET**, and the inspected daily script ends at local reconciliation without a copy command. Existing Spark B files were left alone.

After **1,493 pages / 146,280 maps** and one takedown, **146,279 eligible = 14,243 ready bases + 131,881 remaining + 155 failed**. Remaining is **121,293 missing + 10,588 queued or running**; ready increased by **1,697**, with no popular maps missing. Variant regeneration at **1.2.15** needs **12,890 bases = 12,844 analyzed + 46 unresolved**, up **748** against the same target. Ready catalog output is not current selected-package coverage, conversion-order proof, repair approval or workout credit.

Radio's separate publication decision and installation are now recorded, superseding the earlier candidate hold. Its bounded Guest and Pro API checks do not establish signed Pro browser playback, saved history, daily matrix credit or authority for new curation. Later silent station-history checks include Radio in Recent, superseding the earlier exclusion without proving real-account installed persistence.

Source attribution: service plan and coverage at local pin `bb4d5d45ee295e3d3fd8ee3aa58cabd635be9216`. Plan SHA-256 `89b64228ac82e9295e87a78e877ab72990ba24f756b3b91332c4a5b8203bea24`; coverage SHA-256 `e656bbb96c23f956988c6572fb15b821cf045407512f447ae4a348df8d8675d5`. The linked service update identifies the actual ledger/script and publisher sources separately. These identify inspected artifacts, not new public or installed validation by this docs pass.

## December 25 — reporting switch and eight separate live builds

This update covers events after December 24 **3:40 PM ET** through December 25 **3:40 PM ET**. It attributes owner records and read-only JSON counts, not fresh gameplay, API or account checks by this docs pass. Curation stays stopped; scheduled originals and held replacements remain unchanged.

### Christmas Morning: complete runs, not combined Latest acceptance

The December 25 daily completed in scheduled order **`11d65 → 3e7b7 → 74e1 → 11d4d`**. All 12 Results screens were inspected: Christmas Morning, four songs, **15:16**. Each of Easy, Normal and Hard passed Flow, Boxing and Mixed with turns/knees off, plus Mixed 90° with knees on. Easy ran **4:01–5:08 AM ET**, Normal **7:36–11:30 AM ET**, Hard **11:49 AM–1:51 PM ET**, using test account 2 and IWER on Cookie. This is live emulated-headset evidence, not physical Quest acceptance.

**No song may fail or skip.** Grouping the working JSON by exact build, playlist, recipe, device and run evidence, and requiring all four matching scheduled slots, gives the following separate totals. Every row has its own **61 dates × 90 runs = 5,490 complete runs / 21,960 song checks** requirement:

| Tested build | Complete runs / required | Song checks / required | Recorded live scope |
| :--- | :--- | :--- | :--- |
| RC 0.1.10 `integration-dvRaTBLC.js` | **39/5,490** | **156/21,960** | Earlier Spark D IWER, unchanged |
| `integration-CZrTh2pB.js` | **1/5,490** | **4/21,960** | December 23 Flow Easy off/off, unchanged |
| `integration-Cr6zZSV9.js` | **3/5,490** | **12/21,960** | December 24 Boxing/Mixed Easy, unchanged |
| `integration-DW6_s4uD.js` | **1/5,490** | **4/21,960** | December 24 Flow Easy off/off, unchanged |
| `integration-ByHkqbV_.js` | **2/5,490** | **8/21,960** | December 25 Easy Flow and Boxing off/off |
| `integration-BV2X4tBQ.js` | **2/5,490** | **8/21,960** | December 25 Easy Mixed off/off and Mixed 90° knees on |
| `integration-DCO3_CNc.js` | **1/5,490** | **4/21,960** | December 25 Normal Flow off/off |
| `integration-D41lr-yT.js` | **2/5,490** | **8/21,960** | December 25 Normal Boxing and Mixed off/off |
| `integration-DPop3MnU.js` | **1/5,490** | **4/21,960** | December 25 Normal Mixed 90° knees on |
| `integration-7h7C_cNB.js` | **2/5,490** | **8/21,960** | December 25 Hard Flow and Boxing off/off |
| `integration-DUGNLVLb.js` | **1/5,490** | **4/21,960** | December 25 Hard Mixed off/off |
| `integration-DdM7SEJQ.js` | **1/5,490** | **4/21,960** | December 25 Hard Mixed 90° knees on |

Latest changed during the batches; **no single build has all four recipes at any tested difficulty**. Do not pool these builds, older historical JSON results or offline checks, or transfer credit to subsequent Latest releases. The JSON now contains **591 evidence rows across multiple builds: 584 pass/complete, six fail/incomplete and one skip/incomplete**, up by 48 passing rows. Its top-level build still names the RC; the individual row build controls attribution. These are not 591 passing checks on one build. Every failed, skipped, missing or held combination stays required. No date is fully verified. Physical Quest acceptance, published-history reconciliation and installed full publication enforcement remain open.

The owner records **48 accepted `song_play` writes (HTTP 201)** across the three difficulties; the Easy batch additionally records eight `playlist_play` writes at HTTP 201 and 12 uncounted `done` picks without conversion. Saved account history was **not read back**. App and hosted sign-out were verified. Playback, accepted writes and verified saved history remain distinct; Normal/Hard pick and playlist-write totals are not inferred. See [December 25 service evidence](generated-chart-service-api.md#december-25-reporting-switched-playback-is-not-saved-history-readback).

### Offline Normal batch completed separately

By December 24 **10:46 PM ET**, all **24 Normal workouts / 96 songs** for December 25–30 passed in order, with all Results inspected: Flow, Boxing and Mixed off/off plus Mixed 90° with knees on. This supersedes the earlier 14/24 partial checkpoint. The copy remained **`integration-DW6_s4uD.js`**, with all **162 files** matching checksums after the runs. Newer production builds are not covered.

The last six workouts first failed the unchanged three-second sampling check on Chip, then passed on Cookie using the same game copy and check. December 30 Mixed off/off lost 1.2 seconds of audio in the Chip attempt; the Cookie lag at that point was under 0.01 seconds, with at most 0.27 seconds in any song. The Chip stall did not repeat and its cause was not proved. Failed attempts are not erased or extra passes. These were emulated-headset checks with no login and stubbed writes: **offline, not live or physical Quest credit**, and not additions to the live table. Unreleased-date installed checks still require the review link and assigned admin account, labeled **admin preview, unreleased date**; failed access remains `not-checked`, with the date required.

### Inventory reporting actually switched, not curation or publication

The December 25 automatic routine finished at **4:38 AM ET**, exit 0: **146,209 eligible = 12,546 ready bases + 133,508 remaining + 155 failed**. Remaining comprises **121,222 missing + 12,286 queued or running**. The first actual **1.2.15** report records **12,142 bases needing regeneration: 12,094 analyzed + 48 unresolved**. December 24's 10,325 used **1.2.8** and is not a comparable backlog. These are inventory counts, not selection completion, conversion order, repair approval or workout credit. The script's removed Spark B copy first applies to the scheduled December 26 run; that outcome is not yet established.

The publisher's installed Recent follow-up uses synthetic history and does not close real-account readback above. Radio remains a held candidate, with no inspected owner proof of the required real-server loop and explicit publication decision. Neither candidate preparation nor this docs update authorizes publication, new curation, conversions or runs.

Source attribution: service prebake plan and coverage JSON at local pin `cb448994b143e705a28fb545339280556d94896d`, through December 25 **1:51 PM ET**. Plan SHA-256: `b17e561338cc926cde83bd87d59d840a730cc1dfec1554e7ad5a39a8540bb2cb`; coverage SHA-256: `ed482c061d6fc951ff1758998367d6f115433fade16c06ca47ca6836b9034746`. The linked service update separately attributes the publisher's clean committed record at `b5677750e5c6b0e05e9c817403d6737e6733e579`, through **3:39 PM ET**. These pins/hashes identify source observations, not new public or installed validation by this docs pass.

## December 24 — live and local workouts stay build-specific

This update covers events after December 23 **3:48 PM ET** through December 24 **3:40 PM ET**, including in-window events recorded later. It attributes owner records and read-only JSON counts; this docs pass performed no fresh gameplay, API or account checks. Curation remains stopped and the scheduled originals remain unchanged.

### Live December 24 playback, not one combined Latest result

The December 24 Night Before Christmas daily completed in scheduled order **`78ec → 74e5 → 37b9a → 74e9`**, with four-song Results showing **15:54**. Boxing Easy off/off, Mixed Easy off/off and Mixed Easy 90° with knees on passed at **3:24–4:16 AM ET** on `integration-Cr6zZSV9.js`. Flow Easy off/off passed at **6:03–6:20 AM ET** on newer `integration-DW6_s4uD.js`. All were IWER, an emulated headset on Cookie, not physical Quest tests.

**No song may fail or skip.** The working JSON now records these separate build totals:

| Tested build | Complete runs / required | Song checks / required | Scope |
| :--- | :--- | :--- | :--- |
| RC 0.1.10 `integration-dvRaTBLC.js` | **39/5,490** | **156/21,960** | Unchanged Spark D IWER record |
| `integration-CZrTh2pB.js` | **1/5,490** | **4/21,960** | December 23 Flow Easy off/off, unchanged |
| `integration-Cr6zZSV9.js` | **3/5,490** | **12/21,960** | December 24 Boxing/Mixed Easy recipes above |
| `integration-DW6_s4uD.js` | **1/5,490** | **4/21,960** | December 24 Flow Easy off/off |

Do not pool these builds or transfer credit to later Latest releases. The JSON contains **543 evidence rows across multiple builds: 536 pass/complete, six fail/incomplete and one skip/incomplete**, an increase of 16 pass/complete rows since the prior snapshot. Its top-level build still names the RC; each evidence row's build matters. Those rows are not 543 passing checks on one build. All **61 dates × 90 runs = 5,490 complete runs / 21,960 song checks per build** remain required, including missing and held combinations. No date is fully verified. Physical Quest acceptance, published-history reconciliation and installed full publication enforcement remain open.

The first three live runs saved playlist start/finish records but the runner wrongly blocked all 12 per-song history records. The later Flow run saved four `song_play` and two `playlist_play` records with HTTP 201 after the runner correction; account history was not read back. Successful playback, accepted writes and verified saved history are separate claims. See the [December 24 service evidence](generated-chart-service-api.md#december-24-more-ready-bases-separate-playback-and-history-evidence).

### Offline advance results remain separate

- **Easy Boxing/Mixed:** by December 24 **2:27 AM ET**, all **21 workouts / 84 songs** for December 24–30 passed in order on a local mirror of `integration-DDtoUlSy.js`: Boxing off/off, Mixed off/off and Mixed 90° with knees on. All Results screens were inspected. Earlier observation-gap failures later passed with the same three-second sampling limit; failed attempts are not extra credit.
- **Easy Flow:** by **6:02 AM ET**, all **seven workouts / 28 songs** for December 24–30 passed in order on a local copy of `integration-Cr6zZSV9.js`, turns and knees off, with all Results inspected.
- **Normal:** the **12:05 PM ET** checkpoint reports **14 of 24 workouts / 56 songs**, all in order with Results inspected, on a copy of `integration-DW6_s4uD.js`. December 25–27 passed Flow, Boxing and Mixed off/off plus Mixed 90° with knees on; December 28 passed Flow and Boxing off/off. The batch stopped at **11:59 AM ET** at the Coordinator's request. Ten workouts remain: December 28's two Mixed recipes and all four for December 29–30. Production had already moved to `integration-DPtah-WY.js`, so these local results do not cover the newer build.

These offline checks used an emulated headset, no login and stubbed writes. They are owner-reported local playback evidence, not additions to the live JSON totals above, publication proof or physical Quest acceptance. Unreleased-date installed checks still require the review link and assigned admin test account, labeled **admin preview, unreleased date**; failed access is `not-checked`, with the date still required. This update authorizes no runs, conversions or curation.

The daily catalog routine separately reports **146,163 eligible = 10,854 ready bases + 135,154 remaining + 155 failed**. Remaining is **121,176 missing + 13,978 queued or running**. Its outdated 1.2.8 variant backlog is **10,277 analyzed bases + 48 unresolved**; the planned December 25 switch to report against 1.2.15 is not a fresh current-target total or permission to repair published songs. Inventory progress does not earn workout credit.

Source attribution: service prebake plan at local pin `6dba04b48846eb30ea7ba2d38d821e08fa0bae27`, through December 24 **12:05 PM ET**, and working `ops/potd/coverage.json` with SHA-256 `0a99f33c7ce6342e7ca77b9ec5c0390b092ed7cbbff95ba86e51116da4c74126`. The linked service update attributes the separate publisher records through **3:11 PM ET**. No actual post-cutoff outcome is included.

## December 23 — one Latest daily pass, separate from RC and advance checks

This update covers owner records after December 22 **3:40 PM ET** through December 23 **3:48 PM ET**. The scheduled refresh recovered at **4:38 AM ET**, including reconciliation and transfer to Spark B, without a manual retry. Its **4:37:57 AM ET** ledger reports **146,106 eligible = 9,761 ready bases + 136,190 remaining + 155 failed**, after one takedown. Remaining comprises **121,119 missing + 15,071 queued or running**. Heuristic **1.2.8** regeneration still needs **9,182 analyzed bases plus 50 unresolved bases**; no fresh outstanding-selection total is established. Ledger recovery is not playback or complete selected-package coverage.

### Complete workouts remain tied to their tested build

The December 23 Ghost of Christmas daily completed in scheduled order **`11cfe → 1744 → 1f25d → 76a8`** on Latest **Game `682f3348` / UI `4b3ee983`**, served as **`integration-CZrTh2pB.js`**. Spark D IWER, an emulated headset, ran Flow Easy with turns and knees off at normal speed. Visible Results showed four songs and **15:39**. Slots 2–4 recorded `activity pick POST blocked` only at cached playback start; no skip or fatal pick occurred. The single-song prerequisite also completed, but earns no daily credit.

**No song may fail or skip.** The working JSON now contains these separate build totals:

| Tested build | Complete runs / required | Song checks / required | Scope |
| :--- | :--- | :--- | :--- |
| RC 0.1.10 `integration-dvRaTBLC.js` | **39/5,490** | **156/21,960** | Unchanged Spark D IWER record |
| Latest Game `682f3348`, `integration-CZrTh2pB.js` | **1/5,490** | **4/21,960** | December 23 Flow Easy, turns/knees off, Spark D IWER |

These totals must not be added together or transferred to a newer build. All **61 dates**, December 2–January 31, and every missing or held combination remain required; **no date is fully verified**. The JSON contains **527 evidence rows across multiple builds: 520 pass/complete, six fail/incomplete and one skip/incomplete**. Those rows are not 527 passing checks on one build. The owner's 130 historical four-song records all match scheduled order, but all are Flow with turns and knees off and none cover December 24 onward. They are not broad matrix coverage. Physical Quest acceptance, published-history reconciliation and installed full publication enforcement remain open.

### Newer Latest: trial only; Boxing and Mixed untested

On **Game `50e15cd6` / UI `412e74d1`**, `integration-DDtoUlSy.js`, the **3:03–3:10 PM ET** Spark D IWER session completed Carol of the Bells alone, Flow Easy off/off, at normal speed: **756 samples through 234.041 of 234.105 seconds**, natural Results showing **3 minutes 54 seconds**. This adds no four-song credit. Boxing Easy decoded its first daily song but recorded no playback samples or end events before the runner blocked a selected slot-2 `1744` `/v1/picks` request. Mixed never started. **Both daily workouts remain untested**, not athlete failures or skips. The blocked request is not a server rejection; subsequent player behavior is unknown. This does not establish that the cached-playback issue is fixed for selected tracks.

### Advance checks are setup, not acceptance

At the **3:14 PM ET** owner checkpoint, 21 local workouts / 84 songs were assigned for December 24–30: Boxing Easy off/off, Mixed Easy off/off and Mixed Easy 90° with knees on. The **3:18 PM ET** amendment moved setup to Chip. These use the real Latest build locally with scheduled inputs, stubbed writes, no login and no live writes. **No advance outcomes are established by this cutoff.** Future local outcomes must stay separate from installed coverage and publication. Unreleased-date installed checks still require the review link and assigned admin test account, labeled `admin preview, unreleased date`; failed access is `not-checked`, with the date still required. This update authorizes no runs, conversions or curation.

Source attribution: service prebake plan at local pin `22bf61c6e92e4aaaaece1b5454658e4888f99eee`, inspected through December 23 **3:18 PM ET**, and working `ops/potd/coverage.json` with SHA-256 `19f2c4fcabaa9536e4f4c65fe02037842cbc0a47fbe6ef759b8c92ecb379819d`. The [service update](generated-chart-service-api.md#december-23-ledger-recovered-one-build-specific-daily-pass) distinguishes the December 22 repair installation, later builds and their bounded checks. These are owner records and read-only JSON counts, not fresh gameplay validation by this docs pass.

## December 22 — ledger unavailable; single-song success is not daily credit

This update covers owner records after December 21 **3:40 PM ET** through December 22 **3:40 PM ET**. The scheduled service exited 1 at **4:36:16 AM ET**, before reconciliation or transfer, because `@aerobeat/web-contracts` could not load with the service dependency directory absent. The completed inventory of **146,070 records across 1,491 pages is not an eligible-map total**. December 21 remains the last verified ledger: **146,042 eligible = 9,726 ready bases + 136,164 remaining + 152 failed**. There is no fresh variant total, manual retry or worker rollout in this record.

A separately authorized Pro single-song trial on Latest `integration-Dxq7riQf.js` reached visible Playlist Complete at **12:01 PM ET** for Must be Christmas, Flow Easy, turns and knees off, on Spark D with an emulated Quest 3. It recorded 726 normal-speed samples and no skip. **It is not a four-song daily pass and earns no daily coverage credit.** Both December 22 four-song attempts stopped after 43 seconds before playback samples when signed-in lookahead requested an ordinary pick alongside the next package GET. The request was blocked before the GET response; this proves neither an athlete skip nor a missing package. The client repair remained staged, not installed, at this cutoff.

**No song may fail or skip; only complete ordered start-to-Results runs earn credit.** Parsing the unchanged working JSON gives **39/5,490 complete runs and 156/21,960 song checks** for RC 0.1.10 `integration-dvRaTBLC.js`, all IWER on Spark D. All **61 dates**, December 2–January 31, retain every required combination; no date is fully verified. The JSON's 523 evidence rows span multiple builds (516 pass/complete, six fail/incomplete and one skip/incomplete), not 523 passing checks on the current build. Earlier builds and the Latest trial must remain separate. Physical Quest acceptance, published-history reconciliation and installed full publication enforcement remain open.

The owner now permits unreleased-date checks only through the game's review link with an assigned admin test account, never a personal account. Label them **admin preview, unreleased date**. They require the same four-song checks and do not prove publication. Failed review access is `not-checked`, with the date still required. Resumption awaits the installed client repair and a new assigned test slot; this docs update authorizes no runs, conversions or curation.

Source attribution: service prebake plan at local pin `fa4146ecd9c2dd73a7f6218e95d688ee019d7a8c` (December 22 **1:01 PM ET**); unchanged `ops/potd/coverage.json`, last changed at `5bd92c49441bc57bfd90814989c09b3beb99ff85` (December 17 **12:48 AM ET**); and the publisher's December 22 staged-client record described in the [service update](generated-chart-service-api.md#december-22-no-fresh-ledger-cached-playback-repair-not-installed). These are inspected owner records, not fresh live checks or public citations to unpublished revisions.

## December 21 — more missing maps, no new playback credit

This update covers owner records after December 20 **3:40 PM ET** through December 21 **3:40 PM ET**. The scheduled transfer to Spark B completed at **4:37:56 AM ET**. After one takedown, the ledger reports **146,042 eligible maps: 9,726 ready bases, 136,164 remaining and 152 failed**. Remaining comprises **121,061 missing and 15,103 queued or leased**. Missing maps increased by 42 since December 20; ready, queued/leased and failed counts did not change.

All ready bases still need heuristic **1.2.8** variant work: **9,664 analyzed bases need 173,237 selections** (9,599 × 18 + 65 × 7), with **62 unresolved bases**. This is inventory, not conversion attempts or new playback. The owner authorizes scheduled monitoring and history QA only and records no new playback or worker runs. Twelve scheduled history entries still do not establish publication.

**No song may fail or skip; only complete start-to-Results runs earn credit.** The working coverage JSON remains on RC 0.1.10 `integration-dvRaTBLC.js`: **39/5,490 complete runs and 156/21,960 song checks**, emulated Quest only. All **61 dates**, including every held or missing combination, stay in the denominator; no date is fully verified. Physical Quest acceptance, published-history reconciliation and the installed full publication gate remain open. Latest's separate Boss Battle run and artwork observations add no RC playback credit or new run authority.

The successor publisher adds bounded installed Home-return, full-texture and Demo displayed-size evidence. That advances artwork proof, not workout validation, all-screen coverage or PNG fallback after decode failure. The cover worker remains undeployed. See [December 21 installed artwork and limits](generated-chart-service-api.md#installed-artwork-home-returns-full-textures-and-demo-size).

Sources: [December 21 scheduled totals and scope](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/54a753ccea48014e80fefc646b9e0fde6a697f18/.plans/2026-12-10-beatsaver-spark-prebake.md) and [working coverage JSON](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/54a753ccea48014e80fefc646b9e0fde6a697f18/ops/potd/coverage.json). These are attributed owner records, not fresh live checks by this docs pass.

## December 20 — ledger recovery without new playback credit

This update covers owner records after December 19 **4:02 PM ET** through December 20 **3:40 PM ET**. The scheduled service exited 0 at **4:37:26 AM ET** after transferring and renaming the ledger on Spark B. No manual retry or worker launch occurred. The fresh chart ledger reports **146,000 eligible songs: 9,726 ready bases, 136,122 remaining and 152 failed**, after one takedown. Remaining comprises 121,019 missing and 15,103 queued or leased. This supersedes the December 19 stale-ledger checkpoint below, not playback validation.

All 9,726 bases still need heuristic **1.2.8** variant work, including 62 unresolved. The 9,664 analyzed bases need **173,237 selections**: 9,599 need all 18 and 65 need seven (every Flow setting plus Boxing with turns off and knees on). The reduction of 697 known outstanding selections since December 18 is inventory evidence, not a count of conversion attempts, complete selected packages or workouts. The separate artwork snapshot counts published BeatSaver IDs, not this chart-eligible population.

**No song may fail or skip; only complete start-to-Results runs earn credit.** The unchanged coverage JSON remains tied to RC 0.1.10 `integration-dvRaTBLC.js`: **39/5,490 complete runs and 156/21,960 song checks**, emulated Quest only. All 61 dates and every held or missing combination remain in the denominator. No date is fully verified; physical Quest acceptance, published-history reconciliation and the installed full publication gate remain open. Scheduled monitoring and history QA do not authorize more playback or conversion. Latest's separate Boss Battle completion below adds no RC credit.

Sources: [December 20 transfer and partial variant totals](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/ba61788abbd779dbd3fdfe87fa7eb65e1a34c4a4/.plans/2026-12-10-beatsaver-spark-prebake.md) and [unchanged working coverage JSON](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/ba61788abbd779dbd3fdfe87fa7eb65e1a34c4a4/ops/potd/coverage.json). These are attributed owner records, not fresh live checks by this docs pass.

The artwork owner separately records private thumbnail expansion and bounded Latest Guest Search success. The successor publisher's corrected installed Guest captures supersede the earlier Demo Daily content-security-policy failure and pending desktop capture; later Home, focus and Library observations add bounded visible-artwork proof. Demo resolution and installed fallback remain unproven, and artwork checks earn no playback credit or all-screen acceptance. The cover-worker integration remains undeployed; see [server-only artwork and its limits](generated-chart-service-api.md#server-only-artwork-corrected-installed-routes-bounded-proof).

## December 19 — no fresh ledger; Latest check stays separate

This update covers owner records through **4:02 PM ET**. The December 19 scheduled catalog inventory exhausted BeatSaver DNS retries (`EAI_AGAIN`) and exited 1 at **4:02:10 AM ET**, before reconciliation or transfer. Recovery delayed its report until **2:01 PM ET**. December 18 remains the last verified ledger; there is no new converted, remaining or failure count. The next routine check is December 20 at **4:00 AM ET**: monitoring/history QA only, not a manual rerun, Spark work or new playback authorization. The 12 scheduled history entries are not publication records.

The RC 0.1.10 coverage record remains **39/5,490 complete runs and 156/21,960 song checks**, on an emulated Quest, with missing and held combinations still required. Published-history reconciliation and the installed full publication gate remain open. Source: [December 19 failed inventory and retained coverage](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/19410f8/.plans/2026-12-10-beatsaver-spark-prebake.md) and [unchanged working coverage JSON](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/19410f8/ops/potd/coverage.json).

Separately, the owner records a December 18 **7:39 PM ET** guest Flow Auto completion of Boss Battle on Latest Game `0da939dd+`, Spark C CPU, emulated Quest 2: `198ba → a68b → c2ef → ac0a`, no skips, package/ZIP responses 200, and Playlist Complete with four Results rows and 2,100 points. This belongs to Latest, not the RC coverage total. It does not test stance changes, paid combinations, uninterrupted audio or physical-headset performance. The preceding installed selected-package repair covered 65 songs while preserving their base charts; storage verification is not playback credit, and the separate 244-song release remains held. See [Latest selected packages](generated-chart-service-api.md#latest-selected-stance-packages-not-a-live-base-rebuild) and the [dated owner record](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/e5874a4/.plans/2026-12-18-clarity-stance-review.md).

## December 18 — recovered service ledger, unchanged playback credit

The service owner's ordinary **4:00 AM ET** catalog routine completed at **4:38:08 AM ET**, exit 0, and transferred its reconciled ledger to Spark B after the December 16–17 dependency failures. It reports **146,056 eligible songs: 9,725 converted, 136,179 remaining and 152 failed**. All 9,725 converted bases still need heuristic 1.2.8 regeneration (9,663 analyzed, 62 unresolved). These are service inventory counts, not selected-package checks or successful workouts.

**No new playback credit is established by this recovery.** The December 17 RC 0.1.10 checkpoint below remains **39/5,490 complete runs and 156/21,960 song checks**, on IWER rather than physical Quest. Held dates and missing combinations stay required. Neither ledger recovery nor the working JSON closes published-history reconciliation or installs the full publication gate.

Source: [December 18 scheduled recovery and retained playback record](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/46c7fad/.plans/2026-12-10-beatsaver-spark-prebake.md). This docs pass performed no fresh gameplay, live API or hardware check.

## December 17 coverage checkpoint

The service owner's **12:31 AM ET** checkpoint reports **39 complete runs / 156 of 21,960 required song checks** on release candidate (RC) 0.1.10, game `integration-dvRaTBLC.js`. These are guest Flow runs with turns and knees off on Spark D using IWER, an emulated Quest:

| Playlist date | Completed difficulties | Runs / required | Song checks / required |
| :--- | :--- | :--- | :--- |
| December 8–12 (each date) | All five | 5/90 | 20/360 |
| December 14 | All five | 5/90 | 20/360 |
| December 15 | All five | 5/90 | 20/360 |
| December 16 | Easy, Normal, Expert, ExpertPlus | 4/90 | 16/360 |

The denominator remains **61 dates, December 2–January 31: 5,490 complete runs and 21,960 song checks**. No date is complete and no physical Quest acceptance is claimed. December 13, December 16 Hard and December 17–18 remain held. Other modes, turns, knees and missing combinations remain required. Some page captures were black even when rendered XR-eye captures showed 4/4 Results; the owner reported those discrepancies rather than treating them as visual clearance.

The December 7 guest check stopped at Home before Preview: the date was outside the client’s today-plus-nine window. A December 16 Boxing Easy check stopped at Preview, where guest access showed paid-option restrictions. Neither was a song failure or earned playback credit. Paid-route checks await a decision; no alternate route or admin runs were authorized. By **9:47 AM ET**, no runs were active and the idle Spark D claim had been released.

Keep earlier build results separate: RC 0.1.9 reached 76/21,960 passing song checks and RC 0.1.7 reached 40/21,960. The failed RC 0.1.9 December 12 Hard attempt remains recorded and earned no credit. After the API timeout fix, its authorized RC 0.1.10 rerun completed all four songs without skips; both `133b` requests returned 200 and no retry occurred. This verifies that replay, not installed timeout fault injection or client retry behavior. Earlier RC 0.1.4 and Latest successes likewise do not transfer to this candidate or a newer Latest. Offline package repairs do not count as gameplay.

Published-history reconciliation and installed publication enforcement remain open. Across builds, 129 successful journey files matched the four scheduled songs and Results, but only 54 had same-date Eastern timestamps. Neither set establishes publication times. Future scheduled records or available content do not make those dates published: the public archive includes only scheduled dates through today. Preparing future charts or artwork does not authorize early release.

Source: the owner's [dated playback and dependency record](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/c9f8cc6/.plans/2026-12-10-beatsaver-spark-prebake.md) and [working coverage JSON](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/c9f8cc6/ops/potd/coverage.json). These are source records of reported runs, not fresh gameplay validation by this docs pass, an installed acceptance tracker or proof of the calendar's public history.

## December 15 coverage checkpoint

Historical checkpoint: RC 0.1.4 game `BWZTcaEM` had eight complete emulated-Quest guest Flow runs with turns and knees off (32/21,960 checks): December 15 on all five difficulties and December 14 on Easy, Normal and Hard. Those results remain attached to that build, not the December 16 candidate. Source: [December 15 owner record](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/708e65a/.plans/2026-12-10-beatsaver-spark-prebake.md).

## Implemented service behavior

### December 18 — versioned song artwork without new publication

The owner records optional `coverVariants: {png, ktx256, ktx512}` installed for playlist songs and readiness, with the first song's art mirrored on its playlist. The 9,730 private sets include all 244 Daily song slots and 61 playlists; that is stored media, not a larger public calendar or new playback evidence. Released membership, exact stored-chart availability and takedowns still gate delivery. Keep existing art and PNG fallback; future and held artwork remains unavailable.

For You's installed artwork attachment runs after selection and preserves the ordered songs. The pending December 18 observation closed on December 19 at **2:47 PM ET**: the natural guest response carried PNG fallback and three variants for all four songs, mirrored opener `120`, and all 12 asset GETs passed signature/dimension checks. No cache-bust, client visual acceptance or integrated cover-worker rollout is established. See [natural artwork refresh](generated-chart-service-api.md#natural-for-you-artwork-refresh) for the update and [owner record](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/afb7531/.plans/2026-12-18-cover-variants.md) for the installed/local/held distinctions.

Global leaderboard scoring also does not replace playlist validation: it accepts eligible opted-in adults' complete scored workouts, while synthetic service checks and a successful handle-edit flow establish neither the missing signed-in leaderboard completion nor any of the 90 required combinations. See [leaderboards and custom handles](generated-chart-service-api.md#public-leaderboards-and-custom-handles).

### December 17 — future content is not a released playlist

Optional `coverLarge: {webp, ktx2}` now accompanies the existing thumbnail for linked originals. The owner records installation and readback across all 61 records; released artwork files passed HTTP/byte checks while all 90 future URLs returned 404. The existing published-through-today rule is unchanged. Preparing future charts, descriptions or art does not publish a playlist or prove its playback. See the [service update](generated-chart-service-api.md#playlist-artwork-metadata-and-account-progress) for media access and the narrowly approved song-credit correction.

### December 16 — optional media and discovery follow-up

Public playlist objects can include optional `cover` art, and songs can include optional `video` direct HTTPS MP4/WebM URLs. The owner records a cover-only repair across 61 originals and final four-song video URL readbacks for December 16, preserving identities and ordering. Neither metadata change is a new playlist publication or complete playback proof. Rendered Library art and all-song video acceptance remain separate; the one-song emulated-Quest video sample is bounded in the [API update](generated-chart-service-api.md#december-16-playlist-media-and-retryable-package-checks). Do not repeat trial writes or remove videos before Derrick confirms completion.

The December 16 ordinary guest For You read remained ready with four songs. The naturally refreshed popularity aggregate's observed counts support exclusion of marked discovery fixtures; signed creator and authorized paid endpoint verification remain open. This updates the earlier pending-refresh limitation, not those access checks.

### December 15 — public discovery and descriptions

Guests and Free athletes can read released public playlists and ordinary Flow; the former paid-only archive/For You restrictions are historical. Private My Music, current-Friend sharing, copyright and account-safety checks remain separate. A private share is not public community publication. See the [API update](generated-chart-service-api.md#december-15-public-discovery-and-playlist-descriptions) for the precise routes and evidence limits.

- **Popular** (`GET /v1/playlists/popular`) ranks released archive playlists by completed workouts over 30 days, newest first on ties. It is not the paid distinct-athlete statistics report.
- **For You workout** (`GET /v1/workouts/for-you`) returns an unsaved ordered workout, personalized when possible and using a public-popularity fallback for guests. An insufficient-catalog response has no workout to preview. This is distinct from `GET /v1/playlists/mine`, which selects existing archive playlists.
- Public Daily, archive, detail and Popular responses include plain-text `description` when present. Older entries may omit it; removed cards never expose it. The owner records description-only updates to all 61 calendar records, with public readbacks preserving IDs, songs and ordering.
- Draft saves preserve authored descriptions or derive missing copy from the title, song names and pace, never private `themeNotes`. The December 15 repair compares the final song with its predecessor, not the opener, and preserves ambiguous multi-part song names. Local replay reproduced both old errors and verified the fixes. The helper is installed, but the first natural curator draft remains unverified; this does not authorize restarting curation.

The owner records installed guest/Free discovery HTTP checks and independent review. UI/playback acceptance remains separate. Synthetic discovery workouts intentionally influence Popular but are excluded from real statistics; the December 16 follow-up above narrows the remaining installed verification gaps. Sources: [discovery rollout and follow-up](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/1218eb0/.plans/2026-12-15-discovery.md) and [description rollout and repair](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/09dc5fa/.plans/2026-12-15-playlist-descriptions.md).

### Daily and fallback

The calendar maps a date to a playlist id. The day boundary defaults to **05:00 UTC** (midnight Eastern standard time, not year-round local midnight).

- Today's slot serves when its playlist is `scheduled`.
- If that slot is absent or not scheduled, the server chooses the oldest released archive playlist without a tombstoned song and returns `fallback: true`.
- No eligible fallback, or `daily.enabled = false`, produces `404 provider_not_found`. Do not promise that a daily can never be unavailable.
- Released means `scheduled` with a date that has arrived; it is not a separate stored status.

`GET /v1/playlists/mine` is public and selects Recommended, Popular and New To You from the curated archive, personalized only when signed in. It does not compose a new workout. Its popularity input is rebuilt lazily from activity, separately from the completed-workout ranking above, not by a proven nightly scheduler.

### Historical review records

The service retains drafts, checks, reviewer evidence and status logs. Its ordinary path was `draft` → `submitted` → `approved` → `derrick_pending` → `scheduled`, with a distinct approving actor. `changes_requested` and `rejected` record review outcomes. `removed` is controlled by copyright operations; `archived` can record a replaced future original. Neither status authorizes the proposed later metadata archive.

December 3 source added controlled celebration exceptions, canonical source-chart notes-per-second (NPS) workout checks, title-only renaming, intact date moves and revision association/atomic replacement. The backend owner's checkpoint records deployed service `f088ab9` / vendor `be2fc95`. **The pending January move and December replacement were never performed.** Do not use historical BPM-only checks, scripts or actor headers as permission to resume curation.

## Adopted transition, not shipped

The replacement Home and coupled entitlement release still await design/release approval. Direction is public community/BeatSaver discovery through Popular, For You, Newest and Top Rated; free Flow and basic bounded creation; Pro Boxing and fixed difficulty. **Boxing moves to Pro in the same release as the replacement Home, not earlier.** Public community publication is not established merely because private friend sharing works.

The separate automatic For You composer/save service has recorded deployed HTTP acceptance, including a Free private saved snapshot. That is not the existing archive recommendation, deployed Home acceptance or a free-upload entitlement change. Consult its plan for limits and approval checkpoints rather than treating this page as a rollout instruction.

This is a risk-reduction product direction, **not a legal safe-harbor guarantee**. Algorithmic discovery, free music and third-party links do not by themselves establish legal eligibility. Counsel review of actual activities and the new billing offer remains required by the adopted plan.

## Recovery without restarting curation

1. Read the adopted transition plan and `~/.dsh/projects/aerobeat/.curator-work/RESUME.md` before historical curation runbooks. Its final direction cancels all older next steps.
2. Read `GET /v1/playlists/daily`; authorized operators may inspect `GET /v1/admin/calendar` and `GET /v1/admin/playlists` without changing them. Compare current records with the dated handoff; do not assume pending candidates disappeared.
3. If scheduled songs fail after a deploy, have the API owner inspect `ops/guard-scheduled-packages.mjs` and the pinned converter identity in `ops/converter-version`. Preserve scheduled originals and copyright restrictions; do not reject/recreate or schedule a replacement as a workaround.
4. Report an outage to the Coordinator/API owner. Buffer warnings are diagnostic only, not a refill order. Do not recreate Curator/Reviewer sessions or resume old waits as an automatic recovery step.

See [Recovery runbook](../operations/recovery-runbook.md#curation-is-stopped-preserve-serving-playlists).

## Data and source references

Playlist metadata and calendar slots live in `aerobeat-meta` (`playlist#<id>` and `daily#<date>`); activity lives in `aerobeat-activity`. Generated charts remain separate from playlist metadata. Local development uses JSON stores with the same contracts.

- [Adopted direction and retirement boundaries](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/main/.plans/2026-12-03-safe-harbor-execution.md), especially sections 2–3.
- [Corrected product pitch and legal qualification](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/main/.plans/2026-12-03-safe-harbor-pitch.md).
- [Backend cancellation/deployment checkpoint](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/.plans/2026-12-03-curation-api-integration.md).
- [Automatic For You work, not deployed acceptance](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/.plans/2026-12-03-for-you-workouts.md).
- Implemented rules: [playlists.js](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/src/domain/playlists.js), [handler.js](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/src/api/handler.js), [music.js](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/src/domain/music.js), [settings-picks.js](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/src/local/settings-picks.js).
