# Generated Chart Service API

The generative map service turns a song request into playable AeroBeat charts and
keeps a durable cache of everything it has generated. This document is the client
contract: routes, payloads, and the error codes an athlete's app can branch on.

The service is owned by `aerobeat-bsgen-service`. It does **not** own accounts. It
consumes a trust decision from the existing identity system and nothing more.

## What the service stores

Charts, never songs. A worker fetches the song's audio, generates, checks the full
package against AeroBeat's real importer, then stores the package **without the song
file** plus an audio manifest, `aerobeat-generation.json`. The audio is deleted.

The client therefore has one extra step before import: **assembly**.

1. Get the original audio itself. BeatSaver: download the map's archive. Upload: the
   athlete already has it. YouTube: extract it on the device, or, if the device cannot,
   the service sends the audio once alongside the charts (kept at most 24 hours).
2. Check it against the manifest's `verify` field. Archive and upload audio must match
   an exact SHA-256. Extracted YouTube audio varies by stream, so it is checked by
   length within a tolerance. A mismatch is `audio_mismatch`, and the client must not
   import: the notes would be timed to a different song.
3. Replay the manifest's `edits`. bsgen pads up to 2 s of silence before songs that
   start at once and raises quiet songs to a target loudness, and every note is timed
   against that edited audio. Skipping the lead-in makes every note land early.
4. Write the result under `songFilename` and zip everything flat at the archive root.

The reference implementation is `src/client/assemble.js` in `aerobeat-bsgen-service`
(Node + ffmpeg). Verified on a real bsgen package: the rebuilt song matches bsgen's at
0 ms lag, and the assembled package passes `inspectBeatSaverArchive`. The browser
client needs a port (ffmpeg.wasm or WebCodecs); the manifest is the contract.

### Manifest shape

```json
{
  "schema": "aerobeat/generated-audio-manifest",
  "version": 1,
  "source": { "provider": "beatsaver", "mapId": "5aa2", "archiveSha256": "…", "entry": "song.egg" },
  "verify": { "kind": "sha256", "sha256": "…" },
  "edits": { "leadSeconds": 1.55, "gainDb": 4.3 },
  "encode": { "codec": "vorbis", "quality": 6, "container": "ogg" },
  "songFilename": "song.egg",
  "sourceDurationSeconds": 114.08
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

Download the charts-only zip (no song; includes `aerobeat-generation.json`). Assemble
it with the athlete's audio before import.

| Status | Body |
| :--- | :--- |
| `200` | Zip bytes, `content-type: application/zip`, `x-aerobeat-sha256` header |
| `404` | `provider_not_found` when nothing is cached for that map |
| `410` | `taken_down` |

The digest header lets a client verify the download without unzipping it first.

### `POST /v1/requests`

Request generation of a chart that is not cached.

Requires authentication. Body:

```json
{ "provider": "beatsaver", "mapId": "5aa2", "recipe": { "stars": [2,3,4,5,6] } }
```

| Status | Body |
| :--- | :--- |
| `200` | `{chartKey, skipped, packageSha256, stars}` |
| `400` | `invalid_request` |
| `401` | `unauthenticated` |
| `403` | `forbidden_tier` |
| `429` | `quota_exhausted`, `rate_limited` |
| `500` | `generation_failed`, `internal` |
| `503` | `compute_unavailable` |

`skipped: true` means another request had already generated it and this call was served
from cache. That is the common case for popular songs, and clients should treat it as
success rather than a no-op.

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

No signed-in tier is excluded from cold generation. Playlists and batch upload are
paid-only because one request can consume a day's allowance in a single click, not
because the songs are worth more.

## Not yet implemented

Implemented today: the routes above, charts-only storage with the audio manifest, the
reference assembly step, version tiers, takedown with tombstones, the error taxonomy,
cache identity, admission rules, and the generation pipeline. Also implemented: browser assembly
(`assembleGeneratedPackage` in `aerobeat-web-content-authoring`), the YouTube provider
(`aerobeat-vendor-youtube`), and AWS stores (`aerobeat-vendor-aws`, emulator-tested).
Not yet: a shipped browser Vorbis encoder (assembly takes one as a parameter), playlist
and batch endpoints, GPU workers and the API front door on real AWS.