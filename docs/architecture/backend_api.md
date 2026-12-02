# Backend API

AeroBeat has one backend API: **https://api.aerobeat-workouts.com**. `aerobeat-bsgen-service` implements it. It runs on AWS Lambda in `us-east-1`, with DynamoDB tables and S3 storage.

This page is a short map, as of 2026-12-01. The full contract (every route, payload, tier rule and error code) is the [Generated Chart Service API](generated-chart-service-api.md). When the two disagree, that page and the handler code (`aerobeat-bsgen-service/src/api/handler.js`) win.

The Godot-era API design (guest handshakes, workout catalog, mod.io sync, creator uploads, cloud baking) was never built. It is kept in the [archive](../archive/godot-era/architecture/backend_api.md).

## Basics

- **Format:** JSON over HTTPS.
- **Authentication:** `Authorization: Bearer <Cognito ID token>`. Guests send no token.
- **CORS:** allows `https://www.aerobeat-workouts.com`, `https://aerobeat-workouts.com` and `http://localhost:5173`.
- **Errors:** every error is `{code, message, retryable}`. Clients branch on `code` and use `retryable` to decide whether to retry. See [Error taxonomy](generated-chart-service-api.md#error-taxonomy).
- **Browser client:** the game should call the API through `aerobeat-web-api`, which attaches the token and turns errors into `AeroApiError`. See [Browser API Manager](ugc-api-manager-topology.md).

## Route groups

All of these are live.

| Group | Routes | Who | Details |
| :--- | :--- | :--- | :--- |
| Athlete | `GET /v1/me`, `PUT /v1/me/prefs` | Signed in | [`GET /v1/me`](generated-chart-service-api.md#get-v1me) |
| Charts | `GET /v1/maps/:provider/:mapId`, `…/package`, `…/audio` | Anyone; package downloads need an entitlement | [Routes](generated-chart-service-api.md#routes) |
| Picks and library | `POST /v1/picks`, `GET /v1/picks/today`, `GET /v1/library`, `POST /v1/uploads`, `GET /v1/requests/:jobId` | Signed in (job status: anyone with the id) | [`POST /v1/picks`](generated-chart-service-api.md#post-v1picks) |
| Playlists | `GET /v1/playlists/daily`, `GET /v1/playlists`, `GET /v1/playlists/:id`, `GET /v1/playlists/mine` | Daily: anyone. Archive and For You: paid | [Playlists](generated-chart-service-api.md#playlists) |
| Activity and stats | `POST /v1/activity`, `GET /v1/community`, `GET /v1/stats/popular` | Activity: signed in. Community totals: anyone. Popular stats: paid | [`POST /v1/activity`](generated-chart-service-api.md#post-v1activity), [`GET /v1/community`](generated-chart-service-api.md#get-v1community) |
| Athlete rating | `GET /v1/rating`, `POST /v1/rating/claim`, `GET /v1/rating/history` | Signed in; history is paid | [Athlete rating](generated-chart-service-api.md#athlete-rating) |
| Capture Data | `POST /v1/captures`, `POST /v1/captures/:id/complete`, `GET /v1/captures`, `GET /v1/captures/:id` | Signed in, unless opted out | [Capture Data](generated-chart-service-api.md#capture-data) |
| Headset sign-in | `POST /v1/auth/device`, `…/device/token`, `…/device/approve`, `POST /v1/auth/refresh` | A headset gets a code; the athlete approves it on `/link/` while signed in on a phone or computer | Not yet on the contract page; the handler is the source |
| Billing | `POST /v1/billing/checkout`, `…/portal`, `…/webhook` | Signed in; webhook is Stripe only | [Billing](generated-chart-service-api.md#billing) |
| Admin | athlete tier and roles, map takedown and restore, settings, playlist curation, calendar, stats | Admin tier | [Admin: settings, curation and stats](generated-chart-service-api.md#admin-settings-curation-and-stats) |

Two older names still work: `POST /v1/requests` is an alias of `POST /v1/picks`, and `POST /v1/plays` is an alias of `POST /v1/activity`. New code should use the new names.

Providers are `beatsaver`, `upload` and `youtube`. YouTube is experimental and paid-only. AWS cannot reach YouTube, so it needs a home-network relay; a relay was added to `aerobeat-vendor-aws` late on 2026-12-01. Treat YouTube as not available until the contract page says it is live.

## Where the data lives

| Store | Holds |
| :--- | :--- |
| S3 `aerobeat-charts-<account>` | Converted charts, raw bsgen charts, short-lived YouTube audio (expires after 1 day), Capture Data files. Private. |
| DynamoDB `aerobeat-catalog` | Index of generated charts. |
| DynamoDB `aerobeat-queue` | Generation jobs with leases, so two workers never publish the same job. |
| DynamoDB `aerobeat-usage` | Daily and hourly usage counts per athlete. |
| DynamoDB `aerobeat-takedowns` | Takedown tombstones and their audit log. |
| DynamoDB `aerobeat-athletes` | AeroBeat's athlete records: tier, roles, preferences. |
| DynamoDB `aerobeat-meta` | Playlists, libraries, server settings, athlete ratings and other keyed records. See [Playlists and curation](playlists-and-curation.md). |
| DynamoDB `aerobeat-activity` | One row per athlete event: song plays, playlist plays, captures. Community totals are built from it. |
| Secrets Manager | Admin token, Stripe keys. |

Everything is named `aerobeat-*` and tagged `project=aerobeat`. `aerobeat-vendor-aws/ops/deploy.sh` deploys or updates it. How to run and repair it is in the [Recovery Runbook](../operations/recovery-runbook.md).

## Chart generation workers

Generation never runs inside an API request. Workers take jobs from `aerobeat-queue`:

- **Sparks first.** AeroBeat's home GPU machines (four DGX Sparks) make charts in a nightly window, including all backfill.
- **AWS GPU workers as overflow.** The API starts an on-demand AWS GPU worker for athlete requests when work is queued. It stops itself when idle.

See [Recovery Runbook: Generation backfill and Spark GPU windows](../operations/recovery-runbook.md#generation-backfill-and-spark-gpu-windows).

## Not built yet

As of 2026-12-01:

- YouTube songs on the live API (relay added, not yet confirmed live).
- Batch upload.
- Leaderboards. Plays and scores are recorded by `POST /v1/activity`, but nothing ranks athletes yet.
- Most of the game's own UI for these routes (sign-in, billing, picks, rating, capture).
