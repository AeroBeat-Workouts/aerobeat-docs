# Athlete Score and Capture Data

AeroBeat measures how skilled each athlete is. It uses that measure to pick the chart difficulty for them, so the game has no difficulty menu. This page explains the rating, the 0–100 **athlete score** shown to athletes, the API routes that store them, and **Capture Data**, which records an athlete's motion for each run.

Facts are as of 2026-12-02. Each section says whether a part is **live** (deployed on <https://api.aerobeat-workouts.com>), **built** (in a repo, but not in the live game 0.0.158) or **planned** (not built). The built game wiring is in the 0.1.0 release candidate, which has not been released yet.

## Status at a glance

| Part | State (2026-12-02) | Where |
| :--- | :--- | :--- |
| Rating math and difficulty controller | Built, with simulated-athlete tests. Used by the built game (below) | `aerobeat-web-gameplay/src/athlete-rating.js` (commit `21bdbf8`) |
| Mid-song chart switching (seams and live swap) | Built. Used by the built game (below) | `aerobeat-web-gameplay/src/chart-seam.js` (`e19f00d`), `aerobeat-web-content` (`7e43a13`) |
| `song_play` v2 fields, `GET /v1/rating`, guest claim, rating history | **Live**. Live end-to-end check passed | `aerobeat-bsgen-service` (`b4ad303`), `aerobeat-vendor-aws` (`36bb33a`) |
| Capture Data API (presigned upload, list, download, opt-out) | **Live**. Live end-to-end check passed | Same commits |
| Browser API client (`postPlay`, `getRating`, `claimGuestRating`, `getRatingHistory`) | Built, checked against the live API | `aerobeat-web-api` (`e251eb6`, `e77bb70`) |
| Privacy policy text for the rating and Capture Data | **Live** on the website source | `aerobeat-website` (`dea8b1c`) |
| Game wiring, slice 3a: no Difficulty select, the game picks the start chart and switches mid-song, guest ratings in the browser session, posting `song_play` for signed-in athletes | **Built** on `main` (`5f8faeb`, `8e63ea3`, 2026-12-01) and in the 0.1.0 candidate. Not released. E2E: emulated VR (`--journey=adaptive`, `--journey=struggle`) and fake webcam (`--journey=adaptive-webcam`, branch `athlete-webcam-e2e`, not yet on `main`) | `aerobeat-web-assembly`, `aerobeat-web-ui` (`efa45a6`) |
| Level indicator in the gameplay panel, end-of-song card, home badge | Planned. The themed panel awaits Derrick | `aerobeat-web-assembly` |
| Test-only chart forcing for automated runs | `forcedDifficultyPackageId` is **built** on `main` (`70f8db9`). A second hook, `?chart=` / `setChartOverride()` (`1b8e4cd`), was committed on a local branch that is not on GitHub; **not landed** | `aerobeat-web-assembly` |
| Dev mode overlay showing hidden ratings | Planned (slice 4b). The account side (`devMode` in `/v1/me`) is live | `aerobeat-web-assembly` |
| Game motion recorder and uploader | Planned | VR gameplay work in `aerobeat-web-assembly` |
| Replay viewer, ghost mode, keeping the best run per song | Planned | — |

## Terms

- **Chart:** the notes for one song at one difficulty. The chart service (bsgen) makes five charts per song: Easy, Normal, Hard, Expert and ExpertPlus.
- **Stars:** a chart's difficulty on a number scale. Easy is 2 stars and ExpertPlus is 6 stars, one star per step.
- **Rating (`R`):** an athlete's skill, measured in the same stars. A rating of 4.0 means "plays a 4-star chart comfortably".
- **Doubt (`σ`, sigma):** how unsure the rating is, in stars. A new rating is very unsure, so it moves fast.
- **Section:** an 8-bar slice of a song. The rating updates once per section.
- **Rating key:** which of the four ratings a play belongs to: `flow-webcam`, `flow-vr`, `boxing-webcam` or `boxing-vr`. Flow and Boxing are the two game modes; webcam and VR are the two counted input types.
- **Athlete score:** the single 0–100 number shown to the athlete. It blends the four ratings.
- **Guest:** someone who is not signed in.

## What the rating measures

The rating measures **hit rate against an expected hit rate**, not points. Points depend on note density and combo, which differ by chart. Hit rate compared with what someone at your rating should hit is fair across difficulties.

"In flow" means hitting about 85% of notes. The game aims for the hardest chart where the athlete hits about that many.

The idea is the Elo chess rating. The chart section is the opponent, and its star value is its strength. Doing better than expected raises the rating; doing worse lowers it.

### What does not count

These plays do not change the rating:

- Visual Test runs.
- Mouse, touch and keyboard input. Only webcam and VR count.
- Hands mode.
- Practice modifiers that remove notes. Modifiers such as `no_obstacles` still count, because they do not change hits.
- Songs abandoned in their first minute.
- Sections with fewer than 6 notes (too noisy).

The game is responsible for applying these rules before it sends a play. The server only accepts the four rating keys.

## How the rating is computed

All of the math lives in one pure module: `aerobeat-web-gameplay/src/athlete-rating.js`. "Pure" means it has no network, clock or randomness, so the game and the server run the same file. The server keeps a copy at `aerobeat-bsgen-service/src/domain/athlete-rating.js`, marked "vendored from aerobeat-web-gameplay @ 21bdbf8; keep in sync".

### Expected hit rate

For an athlete at rating `R` playing a section of `D` stars:

```
expected(R, D) = 1 / (1 + exp((D − R) / 0.5 − ln(0.85 / 0.15)))
```

When `R` equals `D`, the expected hit rate is 85%. One star easier gives about 97%. One star harder gives about 43%.

### Section result

The section result `s` is weighted hits divided by notes:

| Judgement | Weight |
| :--- | :--- |
| great | 1 |
| good, almost | 0.75 |
| miss | 0 |
| bomb or wall contact | 0 (counts as one missed note) |

### Update after each section

```
R ← R + K · (s − expected(R, D)) · min(1, notes / 16)
K = (0.15 + 0.6 · σ / 1.5), halved after 30 minutes of the session
```

- A new rating starts at `R = 2.0` (Easy) and `σ = 1.5`. A new athlete can move up to about 0.75 stars per section. A settled athlete moves about 0.15.
- Each counted section shrinks `σ` by 2%, down to a floor of 0.25.
- Every 14 days without play adds 0.1 to `σ`, up to 1.0. A returning athlete therefore settles quickly again.
- A song's rating change is the sum of its section updates.

The plan first said `σ` shrinks 7% per section. Simulation showed strong athletes then took 10–35 songs to converge, so the built code uses 2%.

### Difficulty controller (built, not yet in the game)

The controller runs in the game. At each boundary it decides which chart plays next.

- **Target:** the hardest chart with expected hit rate of at least 85%. That is `floor(R)`, clamped to 2–6. While doubt is above its floor, the target is optimistic: `floor(R + σ − 0.25)`.
- **Start of song:** the target chart. The first song of a session starts one step lower, as a warm-up.
- **Step up (slow):** one step, only when the last two sections both scored at least 85% with no run of more than 3 misses.
- **Step down:** one step when the last section scored below 70%.
- **Settling:** no step up for 2 sections after a step down. This stops flip-flopping.
- **Fatigue is asymmetric.** A session clock starts at the first song.
  - First 20 minutes: misses mean the chart is too hard. 5 misses in the last 10 notes step down at the next 4-bar boundary. Two bad sections in a row allow a second step at once.
  - 20–30 minutes: the normal rules.
  - After 30 minutes: misses probably mean tiredness. A step down needs two bad sections in a row, and the rating update uses half `K`.
  - After 20 minutes, a step up needs three good sections. Step-ups stop for the rest of the song if the last 3 sections average 10 points below the session best on that chart.
- **ExpertPlus is the ceiling.** Ratings above 6 are allowed, but the chart never goes past ExpertPlus.

The simulation (`aerobeat-web-gameplay/scripts/validate-athlete-rating.js`, 8 seeds, 40 songs) converged athletes at 2.5, 4.0 and 5.8 stars to within ±0.3 stars in at most 0, 0 and 3 songs.

### Switching charts mid-song (built, not yet in the game)

All five charts of a bsgen song share one tempo and one beat grid. A check on 20 real songs confirmed this for all 20 (`aerobeat-bsgen-service/scripts/grid-check.js`). The game can therefore splice: old-chart notes before a switch time `T`, new-chart notes from `T` on.

`T` starts at an 8-bar boundary and may slide up to 8 beats later in half-beat steps. It must have no wall, arc or chain crossing it and a gap of at least 250 ms around it (Boxing: 360 ms, and no hand punching twice within 360 ms). On 5 real songs, a seam was found for 99% of Flow switches and 100% of Boxing switches. See the `aerobeat-web-gameplay` README section "Live chart swaps" for the function names.

## The athlete score (0–100)

Athletes see one number. It is computed in two steps:

1. **Blend** the four ratings, weighted by seconds played on each in the last 30 days. A rating with no play in 30 days drops out. With no play at all, the most recently used rating is shown. With no rating at all, the new-athlete value 2.0 is used.
2. **Normalize:** `score = clamp(round((R_blend − 1.5) / 5 × 100), 0, 100)`.

| Blended rating | Athlete score |
| :--- | :--- |
| 2.0 (new athlete, Easy) | 10 |
| 4.0 (Hard) | 50 |
| 6.0 (comfortable on ExpertPlus) | 90 |
| 6.5 or more | 100 |

Internally the ratings stay on the star scale. Dev mode will show them as `R × 100` (Easy = 200, ExpertPlus = 600).

### Who keeps what

| Athlete | What is kept |
| :--- | :--- |
| Guest | The four ratings live in the browser's `sessionStorage` for the session. Nothing is sent. A new browser session starts at 10 again (planned game behavior). |
| Free (signed in) | The rating is stored on the server and updated by each play. Play events are recorded. |
| Paid | Also the rating history (`GET /v1/rating/history`), for a planned "Trends" chart. |

## API (live)

Base URL: <https://api.aerobeat-workouts.com>. All routes below need a signed-in athlete (`Authorization: Bearer <Cognito ID token>`); without one they return `401 unauthenticated`. The wider API is described in [Generated Chart Service API](generated-chart-service-api.md). Tiers and sign-in are in [Account, Identity, and Entitlements](account-identity-and-entitlements.md).

### `POST /v1/plays` with `song_play` v2 fields

`POST /v1/plays` and `POST /v1/activity` are the same route. It records one play event in the DynamoDB table `aerobeat-activity`. Activity events are now schema version 2. Version-1 events (without the fields below) are still accepted.

Fields added in v2:

| Field | Type | Notes |
| :--- | :--- | :--- |
| `ratingKey` | `flow-webcam`, `flow-vr`, `boxing-webcam` or `boxing-vr` | Any other value is `400 invalid_request` |
| `sections` | array of `{stars, notes, s}` | At most 64 are kept. `stars` 0–10, `notes` 0–10000, `s` 0–1; entries out of range are dropped |
| `accuracy` | number 0–100 | Weighted hits ÷ notes served, as a percentage |
| `avgStars` | number 0–10 | Section stars weighted by notes |
| `rating` | `{before, after}` | Set by the server, not trusted from the client |

When a `song_play` has a `ratingKey` and at least one section, the server:

1. sums the athlete's seconds played per rating key over the last 30 days;
2. loads the athlete's rating record, applies idle-time doubt, then applies each section with the shared module;
3. stores the new record and writes `rating: {before, after}` into the event;
4. returns `201 {id, rating}`, where `rating` has the same shape as `GET /v1/rating`.

The client sends a section summary, not raw hits. The server bounds each field but does not try to detect cheating in v1.

### `GET /v1/rating`

Returns the athlete's rating view:

```json
{
  "ratings": {
    "flow-webcam": {"R": 2.31, "sigma": 1.38, "sections": 4},
    "flow-vr": null, "boxing-webcam": null, "boxing-vr": null
  },
  "playSeconds30d": {"flow-webcam": 180},
  "blended": 2.31,
  "score": 16,
  "updatedAt": "2026-12-01T19:00:00.000Z"
}
```

A rating the athlete has never played is `null`. The values above are an example, not real data.

### `POST /v1/rating/claim` (guest rating claim)

Body: `{"ratings": {"<ratingKey>": {"R": …, "sigma": …, "sections": …}}}`.

This lets a guest who signs up keep the rating they earned in the browser session. The server adopts it only once per account, and only while the account has no rating. It bounds what it adopts:

- `R` is limited to 0–6.5;
- `sigma` is limited to 0.5–1.5, so a claimed rating stays unsure and settles on real play;
- `sections` is limited to 0–10000.

It returns the rating view on success. A second claim, or a claim on an account that already has a rating, returns `400 invalid_request`.

### `GET /v1/rating/history?days=90` (paid)

Returns `{days, points: [{day, ratingKey, R}]}`, one point per day and rating key, built from the `rating.after` value of play events. `days` defaults to 90 and is limited to 1–365. Free athletes get `403 forbidden_tier`. Paid and admin tiers are allowed.

### Where the data lives

| Data | Store |
| :--- | :--- |
| Rating record | DynamoDB table `aerobeat-meta`, item `pk = rating#<athleteId>`, attribute `rec` = `{ratings: {<key>: {R, sigma, sections, updatedAt}}, playSeconds30d, mostRecentKey, claimedAt?, updatedAt}` |
| Play events (including sections and rating before/after) | DynamoDB table `aerobeat-activity`, one item per event (`athleteId`, `sk` = event id) |
| Athlete preferences (`captureOptOut`) | DynamoDB table `aerobeat-athletes`, attribute `prefs` |
| Capture files | Private S3 bucket `aerobeat-charts-<account>`, keys `captures/<athleteId>/<captureId>.bin.gz` |

### Browser client (built)

`aerobeat-web-api` wraps these routes:

```js
await api.postPlay({ song, ratingKey, sections, accuracy, avgStars, durationSec, completed }); // POST /v1/plays
await api.getRating();                    // GET /v1/rating
await api.claimGuestRating(guestRatings); // POST /v1/rating/claim
await api.getRatingHistory(90);           // GET /v1/rating/history?days=90
```

When signed out, `postPlay` and `getRating` return `null` and send nothing, because guests keep ratings in `sessionStorage`.

## Capture Data (motion capture per run)

**Capture Data** records an athlete's movement for each song and uploads it after the song. Its purpose is replaying runs and reproducing bugs now, and "ghost mode" (playing against your own past run) later.

As of 2026-12-01, the **API and storage are live**. The **game recorder is not built**, so no real gameplay captures exist yet.

### On by default, with opt-out

Capture Data is **on for every signed-in athlete unless they turn it off** (Derrick's decision, 2026-12-01). Guests are never captured.

- `GET /v1/me` returns `capture: true` or `false`, and the athlete's `prefs`.
- `PUT /v1/me/prefs` with `{"captureOptOut": true}` turns it off. `{"captureOptOut": false}` turns it back on. `captureOptOut` is the only preference today.
- With capture off, `POST /v1/captures` returns `403`.

### What a capture contains (planned format)

The format below comes from the Capture Data plan. The game recorder that writes it is not built yet.

| Part | Rate | Contents |
| :--- | :--- | :--- |
| Header | once | athlete id, map (`provider:id`), chart, mode, input (VR or webcam), app version, device, start time |
| VR tracks | 72 Hz | head and both controllers: position (3 floats) and rotation (quaternion, 4 floats) |
| Webcam tracks | about 15 Hz | 33 pose landmarks × (x, y, z, visibility). Never video or images |
| Judge events | per note | note id, time, verdict, timing error in ms |

Files are binary float frames with a JSON header, gzipped. The estimated size is 0.5–1.5 MB per song.

### Capture routes (live)

1. `POST /v1/captures` returns `201 {captureId, uploadUrl, expiresIn: 3600, maxBytes}`. `uploadUrl` is a presigned S3 PUT URL valid for one hour. The game uploads the file straight to S3 with `content-type: application/octet-stream`. This avoids the API's 6 MB request limit.
2. `POST /v1/captures/:id/complete` with `{map, mode, input, durationSec, bytes}` records a `capture` event in `aerobeat-activity`. It is safe to retry; a repeat returns `{recorded: true, repeat: true}`.
3. `GET /v1/captures?map=<provider:id>` lists the athlete's own captures.
4. `GET /v1/captures/:id` returns a presigned download URL, valid for one hour, for the athlete's own capture.

### Retention

- Capture files are deleted automatically **after 90 days** by an S3 lifecycle rule on the `captures/` prefix.
- **Planned:** keep each athlete's **best run per song** (pinned) beyond 90 days, until they turn Capture Data off or delete their account. The privacy policy already promises this. The server has no pinning yet, so today every capture expires at 90 days.

## Privacy

The public privacy policy (<https://www.aerobeat-workouts.com/legal/privacy/>, source `aerobeat-website/legal/privacy/index.html`) says, as of 2026-12-01:

- **Athlete rating:** for signed-in athletes, a skill estimate computed from how they play each section of a song, used to pick the right difficulty.
- **Capture Data:** for signed-in athletes who have not turned it off, head and hand positions in VR, or body landmarks computed from the camera, **never video or images**. Used to replay runs, fix bugs and play against past runs. Deleted after 90 days, except the best run on each song. It can be turned off at any time.
- Activity data is only ever shown as totals across all athletes.
- Account deletion is on request by email, within 30 days.

Leaderboards are planned to rank song scores only within the same mode and input. The rating itself is never shown to other athletes today.

## Verifying it works

- **Server unit tests:** `cd aerobeat-bsgen-service && npm test` (120 tests at `b4ad303`; rating and capture tests are in `test/rating-capture.test.js`).
- **Rating model simulation:** `aerobeat-web-gameplay/scripts/validate-athlete-rating.js`.
- **Live end-to-end check:** `aerobeat-vendor-aws/ops/e2e-rating-capture.sh`. It signs in as a dev test account (credentials come from AWS Secrets Manager; never print them), exercises claim, plays, rating, history, capture upload, download and opt-out, and then resets that account. It passed 19/19 at `36bb33a`.
- **Live client check:** `aerobeat-web-api/scripts/live-rating.mjs` (needs a dev account ID token in `AEROBEAT_TOKEN`).
- **Quick smoke test:** `curl -s https://api.aerobeat-workouts.com/v1/rating` should return `401 {"code":"unauthenticated",…}`. A `404` means the rating routes are not deployed.

## Known gaps (as of 2026-12-02)

- **The live game (0.0.158) does not use any of this.** It still has a Difficulty select and sends no plays. The built game (on `main` and in the 0.1.0 candidate) picks the chart itself and posts plays, but it is not released yet.
- **Automated tests can't pick a chart by clicking any more.** They use the test-only hook `forcedDifficultyPackageId` on the `<aero-game>` element, which plays an exact chart with adaptive difficulty off. Athletes never see it.
- **The 90-day capture lifecycle rule and the bucket CORS rule for browser uploads are not in `aerobeat-vendor-aws/ops/deploy.sh`.** That script sets the bucket lifecycle with a full replacement that only lists the 1-day `transient-audio/` rule. Re-running it could remove the 90-day `captures/` rule. Check the bucket lifecycle after any redeploy.
- **Best-run pinning and capture deletion on account deletion are not implemented**, although the privacy policy and plan describe them.
- **The 10 MB upload cap is not enforced** by the presigned URL; the server signs the PUT without a size condition.
- **Server and game can disagree on late-session play.** The server applies sections with session minutes counted from the start of each song, so its half-`K` rule only applies inside one very long song. The game uses the real session clock.
- **The server's copy of the rating module must be kept in sync by hand** with `aerobeat-web-gameplay`.

## Sources

- aerobeat-web-assembly/.plans/2026-12-01-athlete-score.md
- gambit-bsgen/.plans/2026-12-01-aerobeat-capture-data.md
- aerobeat-web-gameplay/src/athlete-rating.js
- aerobeat-web-gameplay/README.md
- aerobeat-bsgen-service/src/domain/athlete-rating.js
- aerobeat-bsgen-service/src/domain/rating.js
- aerobeat-bsgen-service/src/domain/activity.js
- aerobeat-bsgen-service/src/api/handler.js
- aerobeat-bsgen-service/test/rating-capture.test.js
- aerobeat-bsgen-service git log (commits b4ad303, 54cca75, 955b949)
- aerobeat-vendor-aws/src/index.js
- aerobeat-vendor-aws/src/lambda.js
- aerobeat-vendor-aws/ops/deploy.sh
- aerobeat-vendor-aws/ops/e2e-rating-capture.sh
- aerobeat-web-api/src/index.js
- aerobeat-web-api/README.md
- aerobeat-web-api/scripts/live-rating.mjs
- aerobeat-website/legal/privacy/index.html (commit dea8b1c)
