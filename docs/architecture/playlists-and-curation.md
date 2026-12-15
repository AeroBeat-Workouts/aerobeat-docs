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

## December 15 coverage checkpoint

The service owner's **3:39 PM ET** record reports eight complete guest workouts on release candidate (RC) 0.1.4, game `BWZTcaEM`: December 15 on all five difficulties and December 14 on Easy, Normal and Hard. All used Flow with turns and knees off in IWER, an emulated headset. That is **32/21,960 song checks** across the 61-date working scope (5,490 required four-song runs), not a complete date or physical Quest acceptance. December 15 has 5/90 runs and 20/360 checks; December 14 has 3/90 and 12/360. Other settings, missing selections and held work remain in the denominator.

Earlier Latest successes remain attached to their tested game builds; they do not accumulate on the RC or a newer Latest. Latest UI `C6CSdF07` returned Daily 200 and opened Indie Energy from Guest Home, but that does not verify playback on Latest game `CZO7QGBw`. Earlier import/automatic-skip and native-audio-end failures were followed by specific successful retests, not blanket clearance. Offline package repairs likewise do not count as gameplay. Published-history reconciliation and installed publication enforcement remain open.

Source: the owner's [dated playback record](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/708e65a/.plans/2026-12-10-beatsaver-spark-prebake.md) and [working coverage JSON](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/708e65a/ops/potd/coverage.json). These are source records of reported runs, not an installed acceptance tracker or proof of the calendar's public history.

## Implemented service behavior

### December 15 — public discovery and descriptions

Guests and Free athletes can read released public playlists and ordinary Flow; the former paid-only archive/For You restrictions are historical. Private My Music, current-Friend sharing, copyright and account-safety checks remain separate. A private share is not public community publication. See the [API update](generated-chart-service-api.md#december-15-public-discovery-and-playlist-descriptions) for the precise routes and evidence limits.

- **Popular** (`GET /v1/playlists/popular`) ranks released archive playlists by completed workouts over 30 days, newest first on ties. It is not the paid distinct-athlete statistics report.
- **For You workout** (`GET /v1/workouts/for-you`) returns an unsaved ordered workout, personalized when possible and using a public-popularity fallback for guests. An insufficient-catalog response has no workout to preview. This is distinct from `GET /v1/playlists/mine`, which selects existing archive playlists.
- Public Daily, archive, detail and Popular responses include plain-text `description` when present. Older entries may omit it; removed cards never expose it. The owner records description-only updates to all 61 calendar records, with public readbacks preserving IDs, songs and ordering.
- Draft saves preserve authored descriptions or derive missing copy from the title, song names and pace, never private `themeNotes`. The December 15 repair compares the final song with its predecessor, not the opener, and preserves ambiguous multi-part song names. Local replay reproduced both old errors and verified the fixes. The helper is installed, but the first natural curator draft remains unverified; this does not authorize restarting curation.

The owner records installed guest/Free discovery HTTP checks and independent review. UI/playback acceptance remains separate. Synthetic discovery workouts intentionally influence Popular but are excluded from real statistics; cached paid-statistics exclusion still awaits natural refresh and an authorized read. Sources: [discovery rollout](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/0bd99fa/.plans/2026-12-15-discovery.md) and [description rollout and repair](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/09dc5fa/.plans/2026-12-15-playlist-descriptions.md).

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
