# Backend API

AeroBeat has one backend API: **https://api.aerobeat-workouts.com**. `aerobeat-bsgen-service` implements it. It runs on AWS Lambda in `us-east-1`, with DynamoDB tables and an S3 bucket.

This page lists every route group. The full contract for chart routes, payloads and error codes is in the [Generated Chart Service API](generated-chart-service-api.md).

The Godot-era API design (guest handshakes, workout catalog, mod.io sync, creator uploads, cloud baking) was never built. It is kept in the [archive](../archive/godot-era/architecture/backend_api.md).

## Basics

- **Format:** JSON over HTTPS.
- **Authentication:** `Authorization: Bearer <Cognito ID token>`. Guests send no token.
- **CORS:** allows `https://www.aerobeat-workouts.com`, `https://aerobeat-workouts.com` and `http://localhost:5173`.
- **Errors:** every error is `{code, message, retryable}`. Clients branch on `code` and use `retryable` to decide whether to retry. The code list is in the [chart service API](generated-chart-service-api.md#error-taxonomy).
- **Browser client:** the game should call the API through `aerobeat-web-api`, which attaches the token and turns errors into `AeroApiError`.

## Routes

### Athlete

| Route | Who | What |
| :--- | :--- | :--- |
| `GET /v1/me` | Signed in | The signed-in athlete: `{athleteId, tier, email?}`. `401 unauthenticated` otherwise. |

### Charts

| Route | Who | What |
| :--- | :--- | :--- |
| `GET /v1/maps/:provider/:mapId` | Anyone | Is a chart cached? `200` hit or `404` miss. Never generates. |
| `GET /v1/maps/:provider/:mapId/package` | Anyone | Download the converted charts (no audio). |
| `GET /v1/maps/:provider/:mapId/audio` | Anyone | Server-delivered audio for sources a browser cannot reach (YouTube). Kept at most 24 hours. |
| `POST /v1/uploads` | Signed in | Stage the athlete's own audio file (up to 64 MB). Returns a `mapId`. |
| `POST /v1/requests` | Signed in | Ask for a chart to be generated. Counts against the daily allowance. Returns `202` with a job id, or `200` if already cached. |
| `GET /v1/requests/:jobId` | Anyone with the id | Job status: `queued`, `leased`, `done` or `failed`. |

Providers are `beatsaver`, `upload` and `youtube`. YouTube is experimental and paid-only; the deployed API currently refuses it because AWS cannot reach YouTube yet.

### Billing

| Route | Who | What |
| :--- | :--- | :--- |
| `POST /v1/billing/checkout` | Signed in | Returns `{url}` for a Stripe-hosted payment page for AeroBeat Premium. |
| `POST /v1/billing/portal` | Signed in | Returns `{url}` for the Stripe billing portal (cancel, change card). |
| `POST /v1/billing/webhook` | Stripe only | Signed payment events. Sets the athlete to `paid` or `free`. |

### Admin

| Route | Who | What |
| :--- | :--- | :--- |
| `POST /v1/admin/athletes/:athlete/tier` | Admin | Set a tier. `:athlete` is an athlete id or email. Body `{tier, reason}`. |
| `DELETE /v1/admin/maps/:provider/:mapId` | Admin | Take a map down and block regeneration. Body `{reason}`. |
| `POST /v1/admin/maps/:provider/:mapId/restore` | Admin | Lift a takedown. Body `{reason}`. |

## Where the data lives

| Store | Holds |
| :--- | :--- |
| S3 `aerobeat-charts-<account>` | Converted charts, raw bsgen charts, short-lived YouTube audio (expires after 1 day). Private. |
| DynamoDB `aerobeat-catalog` | Index of generated charts. |
| DynamoDB `aerobeat-queue` | Generation jobs with leases, so two workers never publish the same job. |
| DynamoDB `aerobeat-usage` | Daily and hourly usage counts per athlete. |
| DynamoDB `aerobeat-takedowns` | Takedown tombstones and their audit log. |
| DynamoDB `aerobeat-athletes` | AeroBeat's athlete records and tiers. |
| Secrets Manager | Admin token, Stripe keys. |

Everything is named `aerobeat-*` and tagged `project=aerobeat`. `aerobeat-vendor-aws/ops/deploy.sh` deploys or updates it.

## Not built yet

- GPU workers on AWS. Generation workers have run on home GPU machines; the AWS GPU quota was approved on 2026-11-30.
- Playlist and batch-upload endpoints.
- Score sync, leaderboards, profiles or any other progression data. Those stay in the browser today.
