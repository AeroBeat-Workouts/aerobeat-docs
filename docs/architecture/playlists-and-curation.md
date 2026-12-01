# Playlists and curation

AeroBeat makes its own playlists. Every day there is one **daily playlist** of 3–4 songs (about 20 minutes) that anyone can play, including guests. Past dailies form an **archive** that paid athletes can play. Agents curate the playlists a month ahead, and scripts and server rules check their work.

This page describes what is built, what is planned, where the data lives, and how to recover the daily playlist when something breaks. Facts are as of 2026-12-01 unless dated otherwise.

## Terms

- **Athlete:** a player. A **guest** is not signed in. A **free** or **paid** athlete has an account; see [Account identity and entitlements](account-identity-and-entitlements.md).
- **Daily playlist ("the daily"):** the AeroBeat playlist for today. The day changes at 05:00 UTC (midnight US Eastern).
- **Archive:** every AeroBeat playlist whose release date has arrived. Paid athletes can play all of it.
- **For You:** a personal group of three archive playlists for paid athletes: **Recommended**, **Popular** and **New To You**.
- **Pick:** an athlete adding a song to their personal **library**. Paid athletes can pick 12 new songs a day; playlist songs are free.
- **Curator Lead:** an agent session (a DSH Task Lead) that plans themes, picks songs and submits playlists.
- **Reviewer Lead:** a separate agent session that judges submitted playlists. It never edits them.
- **Buffer:** the number of days, starting today, that already have a scheduled playlist with no gap.
- **Sparks:** AeroBeat's own GPU machines (spark-a to spark-d) that make charts overnight.

## Built vs planned at a glance

| Piece | State (2026-12-01) |
|---|---|
| Playlist store, review states, calendar, daily with fallback, archive | **Built and deployed** (tiers v2 slice 2, live E2E 16/16) |
| Activity events, popularity, For You group, admin stats | **Built and deployed** (slice 3, live E2E 28/28) |
| Mechanical playlist checks and curator/reviewer hand-off rules | **Built and deployed** (slice 4, live curation E2E 16/16) |
| Theme sources script, watchdog script, Lead runbooks | **Built** as scripts in `aerobeat-vendor-aws/ops/curation/` (slice 5) |
| Reviewer's real-game playlist test | **Built** as `aerobeat-web-assembly/scripts/e2e-playlist-review.mjs` |
| Post-deploy guard for scheduled playlist songs | **Built** (`ops/guard-scheduled-packages.mjs`, runs inside `ops/deploy.sh`) |
| Game client reads the daily from the API | **Built on the menu-integration branch**, not yet on `main` |
| Game client shows For You, archive and library | **Planned.** The integration branch still uses the BeatSaver catalog for recommendations |
| Curator and reviewer Leads running for real, first month of playlists | **Planned** (slice 6). Sources do not show it done |
| Watchdog running on a daily schedule | **Planned.** The script exists; no schedule is recorded in the sources |
| Derrick's review step turning optional after 4 clean batches | **Planned.** The setting exists; nothing counts batches yet |
| Athletes suggesting or voting on songs; "athletes like you" recommendations | **Planned, later** |

## What athletes get

| Athlete | Daily | Archive | For You | Library and picks |
|---|---|---|---|---|
| Guest | Yes | Locked | Locked | No |
| Free | Yes | Locked | Locked | No new picks (cap 0) |
| Paid | Yes | Yes | Yes | 12 new songs a day |
| Admin | Yes | Yes, plus unreleased playlists by id | Yes | Effectively unlimited |

The plan is for the game to show locked features with a Premium badge and a Subscribe button. That UI is planned, not built.

Songs reached through an AeroBeat playlist are free. A song in today's daily can be downloaded by anyone. A song in a released archive playlist can be downloaded by paid athletes. Other songs must be picked first. See [Generated chart service API](generated-chart-service-api.md) for the exact rules.

### The daily playlist

- The calendar maps each date to one playlist id.
- The server serves today's slot if its playlist is `scheduled`.
- If today's slot is empty, or its playlist is no longer scheduled, the server serves a **fallback**: the archive playlist with the oldest release date. The response then carries `fallback: true`.
- If there is no archive at all, `GET /v1/playlists/daily` returns `404 provider_not_found`.
- The setting `daily.enabled = false` turns the daily off (also a `404`).

### The For You group

`GET /v1/playlists/mine` returns three slots, all chosen from the archive. Playlists played in the last 14 days are skipped while other choices exist.

- **Recommended:** the archive playlist that best matches the athlete's taste. Taste comes from the athlete's library and played songs: BeatSaver tags, shared artists (counted double) and closeness to the athlete's median BPM. With no taste data it falls back to the Popular pick (`basis: "popular-fallback"`).
- **Popular:** one of the top 25 archive playlists by unique athletes over 30 days. The choice is stable for one athlete for one day and changes the next day. Before there are enough plays, it picks from the archive itself.
- **New To You:** the newest archive playlist the athlete has never played, or `null`.

Popularity is rebuilt from activity events at most once a day, when the API first needs it. The plan called this a nightly job; as built it is lazy (see Contradictions).

### Hands mode and the playlist screens

The older assembly plan (`2026-11-08-playlists-and-hands-mode.md`) set the UI rules that playlists follow in the game:

- Every playlist, whatever its source, opens the same **preview** screen.
- A difficulty is one remembered choice; the default is Easy.
- Webcam athletes select with their wrists: one wrist hovers, both wrists over the same target select. Menus are world-space UI in PlayCanvas.
- At the end of a song, the planned flow shows the score and then two album covers to choose the next song, with a countdown auto-select.

That plan's slice 4, a "recommended home playlist rotating daily", is now covered by the daily playlist above. For input details see [VR and webcam input](vr-and-webcam-input.md).

## The curation pipeline

Two agent Task Leads under the AeroBeat Coordinator make the playlists. Scripts do the mechanical checks. The server enforces the hand-off rules. The goal is **30 days of approved, scheduled dailies ahead of today** at all times.

### Roles

| Role | Does | Cannot |
|---|---|---|
| Curator Lead | Plans themes, picks songs, queues missing charts, runs checks, submits | Approve its own playlist |
| Reviewer Lead | Re-runs checks, plays every song in the real game, approves or requests changes with evidence | Edit playlists |
| Derrick | Approves early batches before they are scheduled | — |
| Watchdog | Checks the buffer and stuck playlists, sets an alert level | Fix anything |

### Statuses

A playlist moves through these statuses. The usual path is `draft` → `submitted` → `approved` → `derrick_pending` → `scheduled`. The server rejects any move not in this table.

| From | Allowed next statuses |
|---|---|
| `draft` | `submitted` |
| `submitted` | `approved`, `changes_requested` |
| `changes_requested` | `submitted` |
| `approved` | `derrick_pending`, `scheduled`, `rejected` |
| `derrick_pending` | `scheduled`, `rejected` |
| `scheduled` | `rejected` |
| `rejected` | none (final) |

There is no stored `released` status. A playlist is **released** when it is `scheduled` and its date is today or earlier. Released playlists form the archive.

Rules the server enforces on each move:

- **Submit:** the submitter must have a passing check run under its own actor name.
- **Approve:** the approver must be a different actor from the submitter. It needs its own passing check and an `evidence` string (the game test result).
- **Request changes or reject:** a `reason` is required.
- **Schedule:** a date in `YYYY-MM-DD` form is required, and the date must be free. Scheduling writes the calendar slot.
- **Reject a scheduled playlist:** its calendar slot is cleared, so that day falls back.
- **Save a draft:** allowed only while the playlist is new, `draft` or `changes_requested`.
- Every move is appended to the playlist's `log` with time, actor, from, to, and any reason or evidence.

### Hand-off, step by step

1. **Curator, monthly and weekly.** Run `node ops/curation/themes.mjs 60` and the watchdog. Plan themes for days not yet covered, up to 30+ days ahead: holidays and big releases on or just before their date, plain genre or energy days in between.
2. **Curator picks songs.** 3–4 songs per day, 15–25 minutes. BeatSaver first (popular, not NSFW). YouTube only for topical songs BeatSaver lacks.
3. **Curator queues missing charts** at backfill priority with `node ops/enqueue-backfill.mjs <ids file>`. The Sparks make them in their nightly window, weeks before they are needed.
4. **Curator saves and checks.** Save the draft, run `check` as `curator` until it passes (swapping songs as needed), then set `submitted` with a short note on the theme.
5. **Curator wakes the reviewer** with a DSH peer message naming the playlist ids.
6. **Reviewer checks.** Run `check` as `reviewer`; it must pass on its own.
7. **Reviewer plays the playlist** in the real game with `node scripts/e2e-playlist-review.mjs --playlist=<id>` in `aerobeat-web-assembly`. For each song it confirms the API package has Flow and Boxing charts for every difficulty. It plays the hardest difficulty full length in Flow and Boxing, and samples 30 seconds of every other difficulty. Output and screenshots go to `.tmp/playlist-review/<id>/`, ending with an `ORACLE playlist-review PASS|FAIL` line.
8. **Reviewer judges taste:** does it fit the theme, is it a sensible workout (warm-up, peak, no jarring jumps), is anything inappropriate?
9. **Reviewer decides.** Approve with evidence, or request changes with a reason. While Derrick reviews early batches, the reviewer then sets `derrick_pending`.
10. **Release.** Derrick, or the Coordinator on his word, sets `scheduled` with the date. The playlist is released on that date.

### Theme planning

`aerobeat-vendor-aws/ops/curation/themes.mjs [days]` prints JSON for the next N days (default 60). It needs no keys and takes about a minute.

- **US public holidays** from Nager.Date (`date.nager.at`).
- **Observances** from a short built-in list: Valentine's Day, St. Patrick's Day, Halloween, New Year's Eve, April Fools' Day, Star Wars Day.
- **Film, game, album and book releases** from Wikidata (CC0 licence), ranked by how many Wikipedias cover them (at least 5).

Treat the output as a lead list, not truth. Wikidata mixes regional re-releases and ports with real launches, and album and book data is sparse. The curator fills gaps with its own web research and confirms dates from official sources.

Sources that must not be used: TMDB (commercial use is paid) and IGDB (commercial use needs a partnership agreement).

Licensing posture: themes name events but never use their art or logos. Titles stay generic ("Vice City Nights", not a trademark).

Only US holidays are covered today. Other regions are planned, driven by a setting.

### Mechanical checks

`POST /v1/admin/playlists/:id/check` runs `checkPlaylist` (`aerobeat-bsgen-service/src/domain/playlist-check.js`). It judges mechanics only; theme and taste are for the agents. The report is stored on the playlist (the last 10 reports are kept). It passes only if every rule passes.

| Rule | Passes when | Setting |
|---|---|---|
| Song count | 3 to 4 songs | `daily.minSongs` (3), `daily.size` (4) |
| Chart ready | each song has cached charts with at least 5 difficulties | — |
| Chart sanity | no notes past the end of the audio, no empty difficulty | — |
| Audio available | the source still serves the song's audio | — |
| Not explicit | no BeatSaver NSFW flag and no word from a short explicit-word list in title or artist | — |
| No recent repeat | the song is not in another scheduled playlist within 12 weeks (84 days) of this playlist's date | — |
| Length | total 15 to 25 minutes | `daily.minMinutes` (15), `daily.maxMinutes` (25) |
| No repeated artist | every artist appears once | — |
| BPM spread | fastest minus slowest is at least 10 BPM (2+ songs) | — |
| Warm-up first | the first song's BPM is at or below the median | — |
| Hardest not last | with 3+ songs, the last song is not the fastest | — |
| BPM known | every song has a BPM (otherwise the three BPM rules are replaced by this failure) | — |

BPM stands in for difficulty in the order rules.

### YouTube songs

YouTube is only for recent or topical songs that BeatSaver does not have.

- Audio is fetched through the home-network mirror. As with athlete requests, AWS stores charts only, never the audio; the game fetches the audio itself.
- There is **no separate curation budget** (Derrick, 2026-12-01). Only the existing hourly rate limits that protect the mirror and the YouTube account apply. The athlete-facing limit is the setting `youtube.paidPerHour` (default 10).
- Planned rule: a YouTube song is kept only if the mirror's availability check passes the day before release. No code enforces this yet beyond the general "audio available" check.

### Calendar and the watchdog

- **Target:** 30 days of scheduled dailies ahead of today.
- **Monthly:** the curator plans themes for days 31–60 and builds them.
- **Weekly top-up:** keeps the buffer at 30 or more.
- **Empty days never go out empty:** the server falls back to an archive playlist automatically.

`AWS_PROFILE=aerobeat node ops/curation/watchdog.mjs` (in `aerobeat-vendor-aws`) reads the deployed API with the admin token and prints one JSON verdict. It is meant to run daily.

| Exit code | Level | Trigger | Who is told |
|---|---|---|---|
| 0 | ok | buffer 21+ days and no problems | — |
| 1 | warn | buffer under 21 days, or any problem below | AeroBeat Coordinator |
| 2 | alert | buffer under 14 days | Derrick |
| 3 | emergency | buffer under 7 days | Derrick; the curator must catch up now (fallbacks already cover the gap) |

Thresholds are settings: `curation.warnDays`, `curation.alertDays`, `curation.emergencyDays`.

Problems it flags:

- a playlist `submitted` for more than 2 days (review is late);
- a playlist in `changes_requested` for more than 2 days (curator has not resubmitted);
- 3 or more change requests on one playlist (needs a human);
- a `scheduled` playlist with no approval evidence in its log;
- a playlist in `derrick_pending` for more than 3 days.

The script prints the verdict; it does not send messages itself. Whoever runs it (a scheduled DSH job, once set up) routes the alert.

## Admin API

All routes are on `https://api.aerobeat-workouts.com` and need an admin bearer token. Operations scripts use the admin token stored in AWS Secrets Manager as `aerobeat-admin-token`. Curation calls must also send `x-aerobeat-actor: curator` or `x-aerobeat-actor: reviewer`; without it the actor is `admin`.

| Route | What |
|---|---|
| `POST /v1/admin/playlists` | Save or replace a draft: `{id, title, theme, songs: [{provider, mapId}]}` |
| `POST /v1/admin/playlists/:id/check` | Run the mechanical checks; store and return the report |
| `POST /v1/admin/playlists/:id/status` | Move status: `{to, reason?, evidence?, date?}` |
| `GET /v1/admin/playlists` | Every playlist, with status, checks and log |
| `GET /v1/admin/calendar` | `{today, bufferDays}` |
| `GET /v1/admin/stats` | 30-day totals by event kind, mode and input, plus the top 10 items |
| `GET /v1/admin/settings`, `PUT /v1/admin/settings` | Read or change settings; `PUT` takes `{changes: {...}, reason}` |
| `GET /v1/playlists/:id` (as admin) | The full record of any playlist, released or not |

Athlete-facing playlist routes (`/v1/playlists/daily`, `/v1/playlists`, `/v1/playlists/:id`, `/v1/playlists/mine`, `/v1/picks`, `/v1/picks/today`, `/v1/library`, `/v1/activity`, `/v1/stats/popular`) are documented in [Generated chart service API](generated-chart-service-api.md). Athletes never see the review log or checks.

Example: save, check and submit as the curator.

```sh
B=https://api.aerobeat-workouts.com
H=(-H "authorization: Bearer $ADMIN_TOKEN" -H 'content-type: application/json' -H 'x-aerobeat-actor: curator')
curl "${H[@]}" -X POST -d '{"id":"2027-01-01-new-year","title":"Fresh Start","theme":"New Year","songs":[{"provider":"beatsaver","mapId":"5aa2"}]}' $B/v1/admin/playlists
curl "${H[@]}" -X POST $B/v1/admin/playlists/2027-01-01-new-year/check
curl "${H[@]}" -X POST -d '{"to":"submitted"}' $B/v1/admin/playlists/2027-01-01-new-year/status
```

## Settings

Settings are server-side values read with code defaults (`DEFAULT_SETTINGS` in `aerobeat-bsgen-service/src/local/settings-picks.js`). Change them with `PUT /v1/admin/settings`; no deploy is needed.

| Key | Default | Used by |
|---|---|---|
| `daily.enabled` | `true` | daily on or off |
| `daily.releaseHourUtc` | `5` | when the playlist day rolls over |
| `daily.size` / `daily.minSongs` | `4` / `3` | song count check |
| `daily.minMinutes` / `daily.maxMinutes` | `15` / `25` | length check |
| `curation.derrickBatches` | `4` | planned: batches Derrick checks personally (not enforced yet) |
| `curation.warnDays` / `alertDays` / `emergencyDays` | `21` / `14` / `7` (watchdog defaults) | watchdog |
| `tiers.free.dailyNewSongs` / `tiers.paid.dailyNewSongs` | `0` / `12` | pick cap |
| `youtube.paidPerHour` | `10` | YouTube pick rate limit |
| `recommended.count` / `recommended.size` | `3` / `10` | defined but not read by any code yet |

The pick-count day uses a fixed 05:00 UTC boundary in the stores, not the `daily.releaseHourUtc` setting.

## Data storage

Production uses DynamoDB in `us-east-1`. Code: `createDynamoMetaStores` and `createDynamoActivityStore` in `aerobeat-vendor-aws/src/index.js`.

**Table `aerobeat-meta`** (partition key `pk`, one item per key):

| `pk` | Holds |
|---|---|
| `settings` | `values` (stored overrides), `updatedAt` |
| `playlist#<id>` | the whole playlist: `id`, `title`, `theme`, `songs`, `status`, `date`, `checks`, `log` |
| `daily#<YYYY-MM-DD>` | `playlistId` for that day (the calendar slot) |
| `pick#<athlete>#<song>` | a library entry: `at`, `via` (`pick`, `daily`, `playlist`, `recommended`) |
| `count#<athlete>#<YYYY-MM-DD>` | counted picks that day, `n`; `expiresAt` 3 days later |
| `pop#30d` | popularity rows and the time they were built |
| `songinfo#<song>` | cached song metadata (tags, BPM, artist) |
| `rating#<athlete>` | athlete rating (see [Athlete score](athlete-score.md)) |

A song key is `<provider>:<mapId>`, with BeatSaver ids lower-cased (for example `beatsaver:5aa2`).

**Table `aerobeat-activity`** (partition key `athleteId`, sort key `sk` = event id `<ISO time>#<random>`): one row per event. Kinds: `song_play`, `playlist_play`, `capture`. Optional fields include `song`, `playlist`, `durationSec`, `completed`, `mode` (`flow`, `boxing`), `input` (`webcam`, `vr`, `mouse`, `touch`, `gamepad`, `keyboard`), `difficulty`, `score`, `calories`. Schema version 2.

Charts themselves live in `aerobeat-catalog` and the S3 chart bucket, like every generated chart.

**Local development** uses JSON files with the same contracts (`aerobeat-bsgen-service/src/local/settings-picks.js`): `settings.json`, `picks.json`, `playlists.json` (keys `p:<id>` and `d:<date>`), `activity.json` and `ratings.json` under the local data root.

Scans: listing all playlists and a library uses a DynamoDB scan with a key prefix. That is fine at current scale.

## Testing

- Unit tests in `aerobeat-bsgen-service/test/`: `playlists.test.js`, `playlist-check.test.js`, `activity.test.js`, `picks.test.js` (run `npm test`).
- Live E2E against the deployed API in `aerobeat-vendor-aws/ops/` (they create test users and playlists and clean up after themselves):
  - `e2e-playlists.sh` — daily, fallback, archive gating, library.
  - `e2e-curation.sh` — checks and the full curator/reviewer hand-off, including refusals.
- Real-game playlist test: `aerobeat-web-assembly/scripts/e2e-playlist-review.mjs`.
- Client integration E2E on the menu-integration branch: `scripts/e2e-integration-api.mjs` (real API, 16/16 on 2026-12-01).

See [Testing](testing.md) for the wider strategy.

## Recovery

**Is today's daily serving?**

```sh
curl -s https://api.aerobeat-workouts.com/v1/playlists/daily
```

A `fallback: true` field means today's slot is empty or not scheduled; athletes still get a playlist. A `404` means there is no archive at all, or `daily.enabled` is false.

**How far ahead are we?** `GET /v1/admin/calendar` returns `bufferDays`. The watchdog gives the full picture and its exit code.

**A scheduled playlist is bad.** Move it to `rejected` with a reason. Its slot clears and the day falls back. Then schedule a replacement for that date.

**Playlist songs stopped downloading after a deploy.** On 2026-12-01 a deploy changed the converter identity (part of the chart cache key), so every stored chart stopped matching and all packages returned `404`. The fix pinned the identity in `aerobeat-vendor-aws/ops/converter-version`. `ops/deploy.sh` now runs `node ops/guard-scheduled-packages.mjs`, which fails the deploy if any song in an approved, `derrick_pending` or scheduled playlist no longer serves. Run it by hand to check.

**The Leads' sessions were wiped.** Everything needed to resume lives in the API: `GET /v1/admin/playlists` lists every playlist with status, check reports and log. Restart the curator and reviewer from the runbook in `aerobeat-vendor-aws/ops/curation/README.md`.

For general incident steps see [Recovery runbook](../operations/recovery-runbook.md).

## Contradictions and gaps between sources

Code is the authority for built behaviour. The plan (`2026-12-01-aerobeat-tiers-v2.md`) differs in these places:

- **Theme data sources.** The plan's round-3 answers approve IGDB and TMDB. A later commit (`e517f8f`, 2026-12-01) dropped both for licensing reasons and uses Wikidata.
- **Play events.** The plan names `POST /v1/plays` writing to `aerobeat-plays`. The code accepts `POST /v1/activity` (and `/v1/plays` as an alias) and writes to `aerobeat-activity`.
- **Popularity.** The plan describes a nightly job writing `pop#<window>#<playlist>` items for 7 and 30 days. The code keeps one `pop#30d` item, rebuilt on demand at most once a day.
- **Theme calendar.** The plan stores `theme#<date>` items. `themes.mjs` only prints JSON; nothing stores themes.
- **Calendar slot.** The plan stores playlist id and status in `daily#<date>`. The code stores only `playlistId`.
- **Fallback choice.** The plan falls back to the least recently *played* archive playlist. The code uses the oldest *released* one.
- **`released` status.** The plan lists it as a status. The code derives "released" from `scheduled` plus a past date.
- **Archive paging.** The plan says the archive is paged. The code returns the whole archive.
- **Derrick's optional step.** The plan makes it optional after 4 clean batches. Nothing counts batches; the reviewer chooses `derrick_pending` by hand.
- **Explicit covers.** The plan checks covers. The code checks the NSFW flag and title/artist words only, not cover images.
- **YouTube budget.** The plan's open question 5 still asks about "20 songs a week" and mentions ~120 songs a month; the round-3 answer is no separate budget.
- **Curator and reviewer identity.** The actor is a self-declared header on the shared admin token. The "different actor" rule keeps honest agents apart; it does not authenticate them.
- **Unused settings.** `recommended.count` and `recommended.size` are defined but unused.

## Sources

- gambit-bsgen/.plans/2026-12-01-aerobeat-tiers-v2.md
- aerobeat-web-assembly/.plans/2026-11-08-playlists-and-hands-mode.md
- aerobeat-bsgen-service/README.md
- aerobeat-bsgen-service/src/domain/playlists.js
- aerobeat-bsgen-service/src/domain/playlist-check.js
- aerobeat-bsgen-service/src/domain/activity.js
- aerobeat-bsgen-service/src/api/handler.js
- aerobeat-bsgen-service/src/local/settings-picks.js
- aerobeat-bsgen-service git log (commits 988cddb, 9cfe3eb, e70d7f6, ec78d3b, c5dd5e4, 866ed6a)
- aerobeat-vendor-aws/src/index.js
- aerobeat-vendor-aws/ops/curation/README.md
- aerobeat-vendor-aws/ops/curation/themes.mjs
- aerobeat-vendor-aws/ops/curation/watchdog.mjs
- aerobeat-vendor-aws/ops/guard-scheduled-packages.mjs
- aerobeat-vendor-aws/ops/e2e-playlists.sh
- aerobeat-vendor-aws/ops/e2e-curation.sh
- aerobeat-vendor-aws git log (commits eb73b81, 8dbdba6, b5b6df3, 8f81563, e517f8f, 891340c)
- aerobeat-web-assembly/scripts/e2e-playlist-review.mjs
- aerobeat-web-assembly-menu-integration/src/integration/api-content.js (commit 25469fb)
