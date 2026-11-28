# Generated Chart Service API

The generative map service turns a song request into playable AeroBeat charts and
keeps a durable cache of everything it has generated. This document is the client
contract: routes, payloads, and the error codes an athlete's app can branch on.

The service is owned by `aerobeat-bsgen-service`. It does **not** own accounts. It
consumes a trust decision from the existing identity system and nothing more.

## What the service stores

Charts, and only charts. A worker fetches the song's audio, uses it to generate, then
discards it. The corpus holds packages; it never holds a song library.

Two consequences worth knowing as a client author:

- A cached chart is served without any audio on our side. The package carries what it
  needs, the same way any other AeroBeat package does.
- A song that has never been requested must be generated first, which takes longer.
  The response tells you which case you got.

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

Download the chart package itself.

| Status | Body |
| :--- | :--- |
| `200` | Zip bytes, `content-type: application/zip`, `x-aerobeat-sha256` header |
| `404` | `provider_not_found` when nothing is cached for that map |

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

This document describes the intended contract. Implemented today: the four routes above,
the full error taxonomy, cache identity, admission rules, and the generation pipeline.
Not yet: multi-version corpus retention, playlist and batch endpoints, and the AWS
vendor implementation.