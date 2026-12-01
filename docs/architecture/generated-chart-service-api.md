# Generated Chart Service API

The generative map service turns a song request into playable AeroBeat charts and
keeps a durable cache of everything it has generated. This document is the client
contract: routes, payloads, and the error codes an athlete's app can branch on.

The service is owned by `aerobeat-bsgen-service`. It does **not** own accounts. It
consumes a trust decision from the existing identity system and nothing more.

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
   playlist starts and one `song_play` event when a song finishes. Guests send nothing.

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

## Cache identity

Two requests return the same cached chart only when all of these match:

| Field | Meaning |
| :--- | :--- |
| `provider` | Which catalogue the map comes from (`beatsaver`, `youtube`, `upload`) |
| `mapId` | The provider's own identifier |
| `inputDigest` | Digest of the provider's archive |
| generator fingerprint | bsgen version, model weights hash, star ladder, seed, and generation options |
| converter fingerprint | AeroBeat converter version and profile |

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

### `GET /v1/me`

The signed-in athlete: `{athleteId, email, tier}`. `401` when not signed in.

### `POST /v1/admin/athletes/:subject/tier`

Admin only. Body `{tier: "free" | "paid" | "admin", reason}`. `subject` is the AeroBeat
athlete id or the athlete's email. Use it to give testers paid access.

### Billing

- `POST /v1/billing/checkout` (signed in): `{url}` of the payment page for AeroBeat
  Premium ($5/month). Promotion codes are accepted.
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
for a song from search. An optional `recipe` (as in the lookup query) is still accepted.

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
`song` is `provider:mapId` (BeatSaver ids lowercase) and `via` is `pick`, `daily` or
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
  `completed: false`).

| Field | Type | Notes |
| :--- | :--- | :--- |
| `kind` | `song_play` or `playlist_play` | Required |
| `song` | string `provider:mapId` | Required for `song_play` |
| `playlist` | string, playlist id | Required for `playlist_play`; also send it on a `song_play` inside a playlist |
| `durationSec` | number | Seconds actually played |
| `completed` | boolean | Finished the song |
| `mode` | `flow` or `boxing` | |
| `input` | `webcam`, `vr`, `mouse`, `touch`, `gamepad` or `keyboard` | |
| `difficulty` | string | For example `Hard` |
| `score` | `{points, accuracy, combo}` | Numbers, all optional |
| `calories` | number | Optional estimate |

Unknown `kind`, `mode` or `input` is `400 invalid_request`. Other fields are optional;
out-of-range numbers are dropped. These events feed Popular, Recommended and New To You,
and later leaderboards, fitness tracking and rewards. `POST /v1/plays` is an older
name for the same route.

### `GET /v1/stats/popular`

Paid. `{window: "30d", playlists: [{kind, id, athletes}], songs: […]}`: the top 25
playlists and songs by unique athletes over 30 days. Rebuilt at most once a day. Only
counts are shown, never who played.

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
cache entry and one takedown target.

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

### Admin: settings, curation and stats

Admin accounts only. The game never calls these.

- **`GET /v1/admin/settings`**, **`PUT /v1/admin/settings`** `{changes: {…}, reason}`:
  server knobs, changed without a code release. Examples:
  `tiers.paid.dailyNewSongs` (12), `tiers.free.dailyNewSongs` (0), `daily.size` (4),
  `daily.minMinutes`/`daily.maxMinutes` (15/25), `daily.releaseHourUtc` (5),
  `daily.enabled`.
- **`GET /v1/admin/playlists`**: every playlist with its status and review log.
- **`POST /v1/admin/playlists`** `{id, title, theme, songs}`: save a draft.
- **`POST /v1/admin/playlists/:id/check`**: mechanical checks (charts ready, audio
  available, nothing explicit, no repeat within 12 weeks, length, no repeated artist,
  tempo order). The report is stored on the playlist.
- **`POST /v1/admin/playlists/:id/status`** `{to, reason?, evidence?, date?}`: move a
  playlist through review: `draft` → `submitted` → `approved` → `scheduled`, with
  `derrick_pending` between the last two while Derrick checks early batches, and
  `changes_requested` or `rejected` (with a reason) to send it back. Submitting and approving need a
  passing check by that actor; the approver must differ from the submitter and give
  evidence; scheduling needs a free date.
- **`GET /v1/admin/calendar`**: `{today, bufferDays}`, how many days ahead are scheduled.
- **`GET /v1/admin/stats`**: 30-day totals by kind, mode and input, plus the top items.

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
| `unauthenticated` | 401 | no | A signed-in route (picks, library, activity) called without a valid token |
| `forbidden_tier` | 403 | no | Not included in the tier: free picking outside the daily, archive, For You, stats, or a package download without an entitlement |
| `quota_exhausted` | 429 | no | Today's new-song picks are used up |
| `rate_limited` | 429 | yes | Burst or hourly limit exceeded (YouTube), independent of the pick cap |
| `provider_payload` | 422 | no | Provider archive readable but contents unusable |
| `archive_invalid` | 422 | no | Archive unreadable, corrupt, or contains unsafe paths |
| `unsupported_format` | 422 | no | Map or metadata version outside the supported set |
| `provider_not_found` | 404 | no | Provider has no such map |
| `provider_unavailable` | 502 | yes | Provider 5xx, timeout, or transport failure |
| `audio_unavailable` | 422 | no | Map exists but its audio cannot be obtained |
| `compute_unavailable` | 503 | yes | No generation capacity; request is queued |
| `generation_failed` | 500 | yes | Generator ran but output failed acceptance |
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
| Queue priority | n/a | normal | higher | highest |

Replays and AeroBeat playlist songs never count against the cap. YouTube songs are an
experimental paid feature, limited to 10 per athlete per hour on top of a shared hourly
limit; the live API does not offer YouTube yet (it needs a home-network relay).

## Not yet implemented

Live: everything above on https://api.aerobeat-workouts.com, sign-in (email and Google),
tiers, Stripe billing, picks and library, playlists and For You, activity and stats,
curation routes, the on-demand GPU worker, the ffmpeg.wasm browser encoder, uploads and
job status. Not yet: YouTube on the live API, batch upload, and the game's own UI for
sign-in, billing, picks, playlists and activity (`aerobeat-web-api` is the place for
these calls).
