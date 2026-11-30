# Generated Chart Service API

The generative map service turns a song request into playable AeroBeat charts and
keeps a durable cache of everything it has generated. This document is the client
contract: routes, payloads, and the error codes an athlete's app can branch on.

The service is owned by `aerobeat-bsgen-service`. It does **not** own accounts. It
consumes a trust decision from the existing identity system and nothing more.

## Where it runs

https://api.aerobeat-workouts.com (AWS us-east-1). The game at aerobeat-workouts.com
calls it directly; CORS allows that origin and localhost:5173 for development.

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
| `404` | `provider_not_found` when nothing is cached for that map |
| `410` | `taken_down` |

The digest header lets a client verify the download without unzipping it first.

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
request charts with `POST /v1/requests` using that `mapId`. The service deletes the
audio after generation; the athlete re-attaches the same file, checked by that hash.

### `POST /v1/requests`

Request generation of a chart that is not cached.

Requires authentication. Body:

```json
{ "provider": "beatsaver", "mapId": "5aa2", "recipe": { "stars": [2,3,4,5,6] } }
```

| Status | Body |
| :--- | :--- |
| `200` | `{state: "done", chartKey, skipped, packageSha256, stars}`: already cached |
| `202` | `{state: "queued", jobId, chartKey}`, `Location: /v1/requests/:jobId` |
| `400` | `invalid_request` |
| `401` | `unauthenticated` |
| `403` | `forbidden_tier` |
| `429` | `quota_exhausted`, `rate_limited` |
| `500` | `generation_failed`, `internal` |
| `503` | `compute_unavailable` |

Generation runs on a worker, not inside the request; poll `GET /v1/requests/:jobId`.
Only newly queued work counts against the athlete's daily allowance. Joining work
another athlete already queued is free.

`skipped: true` means another request had already generated it and this call was served
from cache. That is the common case for popular songs, and clients should treat it as
success rather than a no-op.

### `GET /v1/requests/:jobId`

`{jobId, state, attempts}` with `state` one of `queued`, `leased` (running), `done`
(adds `chartKey`, `packageSha256`, `stars`) or `failed` (adds `error`). A failed job
is re-queued by requesting the same song again. Unknown id: `404`.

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
| `unauthenticated` | 401 | no | Cold generation requested without a valid token |
| `forbidden_tier` | 403 | no | Operation not included in the account tier (playlists, batch upload) |
| `quota_exhausted` | 429 | no | Daily cold-generation allowance consumed |
| `rate_limited` | 429 | yes | Burst limit exceeded, independent of quota |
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

Tiers change queue priority and daily allowance, never the code path.

| Tier | Cached songs | Cold generation | Playlists | Batch upload |
| :--- | :--- | :--- | :--- | :--- |
| Guest | yes | no — sign in to request | no | no |
| Free | yes | small daily allowance, normal priority | no | single songs only |
| Paid | yes | larger allowance, higher priority | yes | folder batch |
| Admin | yes | unrestricted | yes | yes |

Today's limits: free 3 new songs a day, paid 50 a day. YouTube songs are an experimental
paid feature, limited to 10 per athlete per hour on top of a shared hourly limit; the
live API does not offer YouTube yet (it needs a home-network relay).

No signed-in tier is excluded from cold generation. Playlists and batch upload are
paid-only because one request can consume a day's allowance in a single click, not
because the songs are worth more.

## Not yet implemented

Live: everything above on https://api.aerobeat-workouts.com, sign-in (email and Google),
tiers, Stripe billing, the ffmpeg.wasm browser encoder, uploads and job status.
Not yet: a GPU worker on AWS (requests queue but are not generated yet), YouTube on the
live API, playlist and batch endpoints, and the game's own UI for sign-in, billing and
song requests (`aerobeat-web-api` is ready for it).
