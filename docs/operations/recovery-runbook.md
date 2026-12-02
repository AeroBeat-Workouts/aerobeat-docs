# Recovery runbook

Use this page to bring AeroBeat back after a production-halting issue or after agent sessions are wiped. It says what runs where, how to republish each piece, how to restart the agent Leads, and how to confirm everything is healthy again.

Facts are as of 2026-12-01 unless dated otherwise. Where a procedure is planned but not built, this page says so. The [Known gaps](#known-gaps) section lists what you cannot yet recover from the docs alone.

## Terms used on this page

- **Game:** the static browser build of AeroBeat, served at <https://www.aerobeat-workouts.com>.
- **API:** the chart service at <https://api.aerobeat-workouts.com>. It serves generated charts, playlists, accounts and billing.
- **bsgen:** the AI chart generator. It runs only on GPU workers, never inside the API.
- **Worker:** a process that takes generation jobs from the shared queue, runs bsgen, checks the result and stores the charts.
- **Spark:** one of four home NVIDIA DGX Spark machines, `dgx-spark-a` to `dgx-spark-d` (spark-a to spark-d). They are shared with the DSH fleet's DeepSeek model.
- **Spark Center Coordinator:** the DSH agent session on `chip` that owns Spark GPU time. It grants GPU windows.
- **Backfill:** bulk, low-priority generation of charts for popular BeatSaver maps ahead of demand.
- **Lead (Task Lead):** a DSH agent session that owns one bounded area of work under the AeroBeat Coordinator.
- **AeroBeat Coordinator:** the DSH agent session (Pico) that assigns AeroBeat Leads.
- **Ops host:** `pico`, the DSH machine that holds the AWS CLI profile `aerobeat` and runs every deploy script below.

## What runs where

| Piece | Where it runs | Source repo | How it is deployed |
| :--- | :--- | :--- | :--- |
| Game (version 0.0.158) | S3 bucket `aerobeat-site-<account>` (private) behind CloudFront, comment `aerobeat-site` | `aerobeat-web-assembly` (build), `aerobeat-website` (hosting, legal pages) | `aerobeat-website/ops/deploy.sh` |
| Legal pages | Same bucket, `/legal/privacy/` and `/legal/terms/` | `aerobeat-website/legal/` | Same deploy, added on every run |
| Review pages (staging) | Same bucket, `/review/` | `aerobeat-web-assembly/design/` | `design/publish-review.sh`; the menu integration build uses `design/publish-integration.sh` on the `menu-integration` branch |
| API | AWS Lambda `aerobeat-api` (Node 22, arm64, 1 GB) behind HTTP API `aerobeat-api` and the custom domain `api.aerobeat-workouts.com`, us-east-1 | `aerobeat-vendor-aws` (AWS adapter), `aerobeat-bsgen-service` (product logic) | `aerobeat-vendor-aws/ops/deploy.sh` |
| Data | DynamoDB tables `aerobeat-catalog`, `aerobeat-queue`, `aerobeat-takedowns`, `aerobeat-usage`, `aerobeat-athletes`, `aerobeat-meta`, `aerobeat-activity` (on-demand billing) | `aerobeat-vendor-aws` | Created if missing by the API deploy |
| Charts | S3 bucket `aerobeat-charts-<account>` (private). `transient-audio/` expires after 1 day | `aerobeat-vendor-aws` | Created if missing by the API deploy |
| Secrets | Secrets Manager `aerobeat-admin-token`, `aerobeat-stripe` (live), `aerobeat-stripe-test`, `aerobeat-dev-accounts` | — | Admin token is created by the API deploy; the others were created by hand |
| AWS GPU workers | EC2 instances from launch template `aerobeat-worker` (g6.xlarge, then g5.xlarge, then g4dn.xlarge). They exist only while there is work | `aerobeat-vendor-aws/src/worker.js`, `src/launcher.js` | The API starts them. Code ships through `ops/publish-worker-code.sh` |
| Spark GPU workers | `~/aerobeat-worker` on spark-a to spark-d, up to 4 processes per Spark | Same worker code, copied by `ops/spark-backfill.sh` | Started by hand from pico, inside a granted window |
| Sign-in | Amazon Cognito user pool `aerobeat-athletes`, app client `aerobeat-game`. Hosted sign-in page on `aerobeat-workouts.auth.us-east-1.amazoncognito.com` | `aerobeat-vendor-cognito`, `aerobeat-web-vendor-cognito` | Configured by hand; the API reads the pool and client ids from its environment |
| Payments | Stripe, live mode, account Gambit Games LLC, product "AeroBeat Premium" ($5/month) | `aerobeat-vendor-stripe` | Stripe-hosted pages; signed webhooks arrive at the API |
| DNS and certificates | Route 53 zone `aerobeat-workouts.com`; ACM certificates for `www`, the bare domain and `api` | — | Created or reused by both deploy scripts |

Every AWS resource is named `aerobeat-*` and tagged `project=aerobeat`. The AWS account also hosts other sites. The agent credentials can change only AeroBeat resources (see `aerobeat-bsgen-service/docs/aws-access-setup.md`).

For the API contract, see [Generated chart service API](../architecture/generated-chart-service-api.md). For sign-in and payment, see [Account identity and entitlements](../architecture/account-identity-and-entitlements.md).

### Credentials you need before anything else

- **On pico:** the AWS CLI (at `~/.local/bin/aws`) with profile `aerobeat` in `~/.aws/credentials`. This is IAM user `aerobeat-agent`. Every command below runs with `AWS_PROFILE=aerobeat`.
- **On each Spark that runs workers:** profile `aerobeat-spark-worker` in `~/.aws/credentials`. This is a narrow IAM user that can only read and write the chart bucket and the `aerobeat-*` tables (policy `aerobeat-vendor-aws/ops/spark-worker-policy.json`).
- **SSH from pico** to `derrick@dgx-spark-a` … `dgx-spark-d` and to `cookie` (which holds the bsgen model weights).

If pico's AWS key is lost, only Derrick can make a new one. The steps are in `aerobeat-bsgen-service/docs/aws-access-setup.md`. Never paste the key into chat.

## Rebuild and republish the game

Recover a published semver release from its kept `/releases/<version>/` build or GitHub Release artifact. Do not rebuild today's `main` and assume it matches a published release. The release tuple pins the assembly and its sibling packages; follow the [release process](release-process.md) to reproduce a candidate and rerun its gates.

Publishing a release to `/review/latest/` is separate from promoting it to the public root. Stable promotion and rollback both need Derrick and the Coordinator's approval. Keep immutable releases unchanged.

### Legacy 0.0.x rebuild procedure

The older public game used the "friend game" build: a signed static snapshot of `aerobeat-web-assembly`. It is **not** the output of `npm run build-release`, which makes an unminified raw proof artifact. The following commands describe that historical path, not permission to deploy a new root build.

1. In `aerobeat-web-assembly` on `main`, with the sibling repos checked out at their pinned commits, run the repo checks:

    ```sh
    npm test
    npm run test:unit
    npm run test:release-pack-policy
    ```

2. Build and sign the game. Output goes to `dist-friend-game/` with a signature sidecar, `friend-game-bundle-manifest.json`:

    ```sh
    npm run build:friend-game
    npm run test:friend-game-static
    ```

3. Freeze the build. Past releases were copied to `.tmp/cpu-r<patch>-verified-<commit>`, for example `.tmp/cpu-r158-verified-4ac9ba3` for 0.0.158. These folders are git-ignored and exist only on pico.
4. Run the end-to-end checks against the frozen build, as described in the [verification standard](verification-standard.md).
5. Publish the frozen folder:

    ```sh
    cd aerobeat-website
    AWS_PROFILE=aerobeat ops/deploy.sh ../aerobeat-web-assembly/.tmp/<frozen-build-dir>
    ```

What the deploy does:

- uploads the build to the bucket root and adds `legal/`;
- caches hashed `assets/` for a year and revalidates everything else;
- leaves `/review/` alone;
- fixes content types for `.wasm`, `.task` and `.glb` files;
- invalidates the whole CloudFront cache (`/*`).

The script is idempotent. Rerunning it also recreates the bucket, certificate, distribution, redirect function and DNS records if any of them are missing.

As of 2026-12-02, semver release tooling is built. Use the [release process](release-process.md) for the current release state, candidate gates, staging and publishing commands. The legacy root-deploy command above is not the semver release command.

## Redeploy the API

Run from pico, in `aerobeat-vendor-aws`, with `aerobeat-bsgen-service` checked out next to it:

```sh
cd aerobeat-vendor-aws
npm install
AWS_PROFILE=aerobeat ops/deploy.sh
```

The script is idempotent. In order, it:

1. creates the chart bucket and its lifecycle rules if missing;
2. creates any missing DynamoDB tables;
3. creates the admin token secret if missing;
4. updates IAM role `aerobeat-api`;
5. bundles `src/lambda.js` with esbuild and updates Lambda `aerobeat-api` and its environment;
6. ensures the HTTP API, certificate, custom domain and DNS record;
7. publishes the worker code to S3 and updates the `aerobeat-worker` launch template;
8. runs the **post-deploy guard** (`ops/guard-scheduled-packages.mjs`). The guard checks that every song in every scheduled, approved or Derrick-pending playlist still serves its package. The deploy fails if any song does not.

**Do not change the converter identity casually.** The identity in `ops/converter-version` is part of the cache key of every stored chart. On 2026-12-01 at 14:00 ET, a deploy recomputed it from changed converter source, and every package returned 404. Since commit `891340c` the identity is pinned in that file, and the deploy only warns when the source drifts. Bump the pin only together with a reconversion of the catalog.

Two other values must match between the API and the workers: `STABLE_VERSION` (bsgen 1.5.3) and `STABLE_WEIGHTS` (the model weights hash). Both are defaults in `ops/deploy.sh`.

## Roll back a release

### Game

Choose the last known-good **kept** release, confirm its version and artifact, and get stable-promotion approval from Derrick and the Coordinator. From the assembly checkout, preview the operation without changing the site:

```sh
scripts/release/publish.sh promote-stable <previous-version>
```

Only after approval, apply it and verify the public version and journeys:

```sh
scripts/release/publish.sh promote-stable <previous-version> --apply --stable-approved
scripts/release/publish.sh verify-stable <previous-version> --apply
```

The script reads the kept `/releases/<previous-version>/` build and deploys it through the website owner. It does not overwrite the immutable release. A historical 0.0.x snapshot may be used only if its frozen folder still exists and its deployment is separately approved; do not assume pico's temporary folders survived a fleet loss.

See [Release process](release-process.md) for the release/stable distinction. Never rerun `release` over an existing published version to perform a rollback.

### API

There is no Lambda version history to switch to. The deploy updates the function code in place and does not publish Lambda versions. To roll back:

1. check out the last good commit of `aerobeat-vendor-aws` and `aerobeat-bsgen-service`;
2. rerun `AWS_PROFILE=aerobeat ops/deploy.sh`;
3. keep `ops/converter-version` unchanged unless the catalog was reconverted.

### Charts

The 2026-12-01 chart sweep saved the rows it changed in `aerobeat-vendor-aws/ops/chart-sweep-2026-12-01-rows.json` so they can be restored. There is no general restore script.

## Restart the playlist curator and reviewer Leads

Daily playlists are made by two agent Leads under the AeroBeat Coordinator. The goal is always 30 days of approved, scheduled daily playlists ahead of today. See [Playlists and curation](../architecture/playlists-and-curation.md) for the product side.

| Lead | Job | Must never |
| :--- | :--- | :--- |
| **Curator** | Plans themes a month ahead, picks 3–4 songs (15–25 minutes) per day, queues missing charts, runs the checks, submits playlists | Approve its own playlists |
| **Reviewer** | Re-runs the checks, plays every song in the real game end to end, approves with evidence or requests changes | Edit a playlist |

The API enforces the split: an actor can only approve what a different actor submitted.

### Where their instructions live

- Runbook for both Leads: `aerobeat-vendor-aws/ops/curation/README.md`.
- Plan and decisions: `gambit-bsgen/.plans/2026-12-01-aerobeat-tiers-v2.md`.
- Each playlist row in `aerobeat-meta` records the curator and reviewer session ids and a log of every status change.

### What each Lead needs

- A DSH session in workspace `~/.dsh/projects/aerobeat` on pico, created by the AeroBeat Coordinator with the `task-lead` preset.
- The AWS profile `aerobeat` (to read the admin token from Secrets Manager `aerobeat-admin-token`).
- On every admin call, the header `x-aerobeat-actor: curator` or `x-aerobeat-actor: reviewer`.
- Curator tools, run in `aerobeat-vendor-aws`:
    - `node ops/curation/themes.mjs 60` lists upcoming holidays and release dates (Nager.Date and Wikidata, no key);
    - `node ops/enqueue-backfill.mjs <ids file>` queues uncached songs at backfill priority;
    - the admin routes `POST /v1/admin/playlists`, `POST /v1/admin/playlists/:id/check` and `POST /v1/admin/playlists/:id/status`.
- Reviewer tools: the same `check` route, and the real-game runner in `aerobeat-web-assembly`:

    ```sh
    node scripts/e2e-playlist-review.mjs --playlist=<id>
    ```

    It plays the playlist's songs on the published game in emulated VR, in Flow and Boxing. Pico runs one browser at a time, so the reviewer may have to wait for other Leads' browsers.

### How to restart them

1. The AeroBeat Coordinator creates two new Task Leads. Give each one its role, the runbook path and the plan path above.
2. Each Lead reads `GET /v1/admin/calendar` and `GET /v1/admin/playlists` to see where the work stands. Every playlist's log shows its last state.
3. The curator resumes at the earliest day without an approved playlist. The reviewer takes every playlist in `submitted`.
4. Run the watchdog (below) to confirm the buffer.

If no playlist is ready for a day, the API falls back to the oldest archive playlist. Athletes always get a daily, so a lost Lead is not an outage.

### Watchdog

```sh
cd aerobeat-vendor-aws
AWS_PROFILE=aerobeat node ops/curation/watchdog.mjs
```

It prints one JSON verdict and exits with:

- `0` ok;
- `1` warn (under 21 buffer days, or a stuck playlist): tell the Coordinator;
- `2` alert (under 14 days): tell Derrick;
- `3` emergency (under 7 days): the curator must catch up now.

It also flags reviews waiting more than 2 days, curators not resubmitting within 2 days, 3 or more review round trips on one playlist, and anything scheduled without review evidence. It is meant to run daily.

## Generation backfill and Spark GPU windows

### How generation is routed

All workers, on AWS or on a Spark, take jobs from the same DynamoDB queue, `aerobeat-queue`. Each job has a lease. A crashed worker's job returns to the queue when its lease lapses.

- **Athlete requests** are queued at priority 1 or higher. The API starts an AWS GPU worker when work is queued and none is running (`WORKER_MIN_QUEUED=1`). That worker stops itself after 10 idle minutes and has a 6-hour hard stop.
- **Backfill** is queued at priority 0. AWS workers run with `MIN_PRIORITY=1`, so they never take backfill. Backfill runs only on the Sparks.

### Who grants Spark time

The Sparks normally run the fleet's DeepSeek model. Any GPU use on a Spark stops DeepSeek for the whole fleet. So:

- Spark GPU time needs a window from the **Spark Center Coordinator**, a DSH session on `chip` (session `session-0c20067c` as of 2026-11-30; confirm with `peer_sessions` on chip).
- The agreed window is nightly, **00:00–06:00 ET** (Derrick, 2026-11-30).
- Do not touch a Spark GPU outside a granted window. A stray CUDA process blocks the Spark Center's stop check.

### Set up a Spark worker host

Run from a DSH host (pico, cookie, chip or byte), not from a Spark. The Sparks' own internet is slow, so everything is downloaded here and copied over.

```sh
cd aerobeat-bsgen-service
ops/setup-gpu-worker.sh derrick@dgx-spark-b        # installs into ~/aerobeat-worker
```

It installs, under `~/aerobeat-worker` on the Spark:

- `bsgen/`, a `gambit-bsgen` checkout with its native rules rebuilt for the Spark's CPU;
- `.venv/`, Python 3.12 with CUDA torch;
- `bin/` with static ffmpeg, and `node/` with Node 22;
- the bsgen weights, copied from this host's Hugging Face cache or from `WEIGHTS_FROM` (default `cookie`).

It is idempotent and touches no GPU. Set `GPU_CHECK=1` only inside a granted window to run a small GPU test.

Then put the narrow worker key on the Spark as profile `aerobeat-spark-worker` in `~/.aws/credentials`. Derrick created the IAM user `aerobeat-spark-worker`; a lost key needs him.

### Start, watch and stop a backfill night

Run from pico, inside a granted window. The script changes to the projects folder itself, so the `--ids` path is relative to `~/.dsh/projects/aerobeat`:

```sh
cd ~/.dsh/projects/aerobeat/aerobeat-vendor-aws
AWS_PROFILE=aerobeat ops/spark-backfill.sh start --ids aerobeat-vendor-aws/ops/backfill-ids.txt
ops/spark-backfill.sh status
ops/spark-backfill.sh stop
```

What `start` does:

1. with `--ids`, queues the next batch (default 1,300 maps) from the popularity-ordered list `ops/backfill-ids.txt` (23,539 BeatSaver maps, non-NSFW, 8 minutes or shorter, most upvoted first). Maps that already have charts are skipped;
2. copies the current service code to each Spark and installs its dependencies;
3. starts 4 worker processes per Spark under `setsid`, with `NO_SHUTDOWN=1` so a worker never powers off a Spark;
4. arms a hard stop at `--until` (default 05:40 ET, before the window ends).

Defaults: all four Sparks (`--hosts` to choose), 4 processes each (`--procs`). Logs are `~/aerobeat-worker/backfill-<n>.log` on each Spark. `stop` sends SIGTERM to every worker; a worker finishes or abandons its job, and an abandoned job returns to the queue when its lease lapses.

Measured capacity: 4 processes per Spark is the sweet spot, 1.72 times one process. Two Sparks scale nearly linearly. The top 2,000 maps take about 16 hours on one Spark (`aerobeat-bsgen-service/docs/stress-results.md`).

### Other generation scripts

- `aerobeat-vendor-aws/ops/sweep-charts.mjs [--requeue]` checks every stored chart for notes past the end of the audio. With `--requeue` it removes bad rows and queues them again at backfill priority.
- `aerobeat-bsgen-service/scripts/precompute.js` and `scripts/stress.js` are proof and load tools. They use local file stores, not the production queue. Do not use them to fill production.
- `aerobeat-bsgen-service/scripts/worker.js` is also a local-store worker. The production worker is `aerobeat-vendor-aws/src/worker.js`.

### AWS GPU worker image

The AWS worker boots from an AMI built with `aerobeat-vendor-aws/ops/provision-worker-host.sh`. Code fixes do not need a new image: `ops/publish-worker-code.sh` uploads source that the worker pulls at each boot. `ops/worker-template.sh <ami-id>` points the launch template at a new image. The API deploy runs both of the last two for you.

## Confirm recovery

Run these after any recovery. All of them use the real deployed services.

| Check | Command (from pico) | Healthy result |
| :--- | :--- | :--- |
| Game is up | `curl -sI https://www.aerobeat-workouts.com/` | `200`; open it and check the version shown matches the release |
| Bare domain redirects | `curl -sI https://aerobeat-workouts.com/` | `301` to `https://www.aerobeat-workouts.com/` |
| Legal pages | `curl -sI https://www.aerobeat-workouts.com/legal/privacy/` | `200` |
| API answers | `curl -s https://api.aerobeat-workouts.com/v1/playlists/daily` | `200` with today's playlist (the daily rolls over at 05:00 UTC) |
| Playlist songs serve | `cd aerobeat-vendor-aws && AWS_PROFILE=aerobeat node ops/guard-scheduled-packages.mjs` | Exit 0, `N/N playlist songs serve` |
| Curation buffer | `AWS_PROFILE=aerobeat node ops/curation/watchdog.mjs` | Exit 0 |
| Playlists and library | `ops/e2e-playlists.sh` | All `ok` |
| Curation hand-off | `ops/e2e-curation.sh` | All `ok` |
| Sign-in and roles (Cognito) | `ops/e2e-roles.sh` | All `ok` |
| Athlete score and Capture Data | `ops/e2e-rating-capture.sh` | All `ok` |
| A playlist plays in the real game | `cd aerobeat-web-assembly && node scripts/e2e-playlist-review.mjs --playlist=<id>` | Final line `ORACLE playlist-review PASS` |
| Spark workers | `ops/spark-backfill.sh status` (during a window) | Worker count per Spark and recent log lines |

The `e2e-*.sh` scripts run against production with test accounts and clean up after themselves.

## Known gaps

As of 2026-12-01, these are not documented or not built in the sources:

- **Legacy snapshots may be lost.** Semver tooling now keeps immutable releases; confirm the chosen version actually exists before rollback. Older 0.0.x temporary snapshots are not a substitute for kept releases, and may be unavailable after pico's disk is lost.
- **The freeze step is undocumented.** Sources name the frozen folders but not the exact copy command or the full release check list for the current 0.0.x builds.
- **GitHub Releases are not wired.** `scripts/submit-release-to-github.js` writes a dry-run file with a hard-coded version `0.0.1`.
- **No API rollback switch.** Lambda versions and aliases are not used, so rollback is a redeploy of older code.
- **No Stripe check.** No script confirms that Stripe webhooks still reach the API. Stripe and Cognito settings themselves were made by hand and have no setup script.
- **The AWS worker AMI build is incomplete in source.** `provision-worker-host.sh` expects `ops/build-worker-ami.sh` to have copied the repos, but that script is not in the repo.
- **The watchdog is not confirmed scheduled.** Its header says to run it daily on a DSH schedule; no source shows that schedule exists.
- **Curator and reviewer Lead session ids are not recorded in docs.** Find them in the playlist logs or with `peer_sessions`.
- **Spark windows are arranged by hand.** The planned worker heartbeat item `aerobeat-workers`, which would let the API hold back AWS workers while Sparks are running, is not built. The API still uses `WORKER_MIN_QUEUED=1`.
- **Backfill state is not recorded.** The backfill was on hold for the map-format audit, which returned "go after three fixes". The sources do not say whether nightly backfill has started.
- **Several READMEs are stale.** `aerobeat-bsgen-service/README.md` still says "Pre-AWS" and "46 cases" (the suite has 120 tests). `aerobeat-vendor-aws/README.md` still lists compute, the API front door and CloudFront under "Not yet".

## Sources

- aerobeat-bsgen-service/README.md
- aerobeat-bsgen-service/package.json
- aerobeat-bsgen-service/docs/aws-access-setup.md
- aerobeat-bsgen-service/docs/aws-seam.md
- aerobeat-bsgen-service/docs/stress-results.md
- aerobeat-bsgen-service/ops/setup-gpu-worker.sh
- aerobeat-bsgen-service/scripts/precompute.js
- aerobeat-bsgen-service/scripts/worker.js
- aerobeat-vendor-aws/README.md
- aerobeat-vendor-aws/src/worker.js
- aerobeat-vendor-aws/ops/deploy.sh
- aerobeat-vendor-aws/ops/converter-version
- aerobeat-vendor-aws/ops/guard-scheduled-packages.mjs
- aerobeat-vendor-aws/ops/spark-backfill.sh
- aerobeat-vendor-aws/ops/enqueue-backfill.mjs
- aerobeat-vendor-aws/ops/sweep-charts.mjs
- aerobeat-vendor-aws/ops/fix-chart-sweep.mjs
- aerobeat-vendor-aws/ops/publish-worker-code.sh
- aerobeat-vendor-aws/ops/worker-template.sh
- aerobeat-vendor-aws/ops/provision-worker-host.sh
- aerobeat-vendor-aws/ops/spark-worker-policy.json
- aerobeat-vendor-aws/ops/e2e-playlists.sh, e2e-curation.sh, e2e-roles.sh, e2e-rating-capture.sh
- aerobeat-vendor-aws/ops/curation/README.md
- aerobeat-vendor-aws/ops/curation/watchdog.mjs
- aerobeat-vendor-aws git log (commit 891340c, converter identity outage fix)
- aerobeat-vendor-cognito/README.md
- aerobeat-vendor-stripe/README.md
- aerobeat-website/README.md
- aerobeat-website/ops/deploy.sh
- aerobeat-web-assembly/README.md
- aerobeat-web-assembly/package.json
- aerobeat-web-assembly/scripts/build-release.js
- aerobeat-web-assembly/scripts/submit-release-to-github.js
- aerobeat-web-assembly/scripts/e2e-playlist-review.mjs
- aerobeat-web-assembly/design/publish-review.sh
- aerobeat-web-assembly/.plans/2026-12-01-release-process.md
- aerobeat-web-assembly/.plans/2026-11-30-map-format-webcam-vr-audit.md
- aerobeat-web-assembly/.plans/skill-draft-aerobeat-delivery.md
- aerobeat-web-assembly-menu-integration/design/publish-integration.sh
- gambit-bsgen/.plans/2026-11-28-aerobeat-bsgen-service-architecture.md
- gambit-bsgen/.plans/2026-11-30-aerobeat-spark-first-generation.md
- gambit-bsgen/.plans/2026-12-01-aerobeat-tiers-v2.md
