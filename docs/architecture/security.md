# Security

AeroBeat's security rests on four rules. Camera video never leaves the device. Untrusted song data is checked before use. Accounts and payments go through providers that handle secrets for us. The AWS footprint is small and fenced off.

This page describes what is in place as of 2026-12-01. The Godot-era security plan (signed bakes, cloud validation sandboxes, mod.io curation, device fingerprinting) was not built; it is kept in the [archive](../archive/godot-era/architecture/security.md).

## 1. Camera and body data stay under the athlete's control

- The camera stream and video frames are processed only in the browser. MediaPipe runs locally in a Web Worker.
- No video or images are ever uploaded.
- Public game snapshots, events and iframe messages carry only bounded plain data, such as scores and counts. They never carry frames, pixels, media streams or raw pose coordinates.
- Movement recordings for replay are stored in browser storage and are only exported when the athlete clicks **Download Data**.
- **Capture Data** is the one exception for movement, and it carries no video. It is the recorded movement of a play: head and hand positions in VR, or body landmarks computed from the camera. It is on for signed-in athletes unless they turn it off (`captureOptOut`); guests are never captured. As of 2026-12-01 the API and storage are live, but the game recorder is **planned**, so no real captures exist yet. Details: [Athlete score: Capture Data](athlete-score.md#capture-data-motion-capture-per-run).
    - Files go straight between the game and a **private** S3 bucket through short-lived presigned links (one upload or download, valid for one hour). The API never carries the bytes.
    - Each athlete can list and download only their own captures.
    - Files are meant to be deleted after **90 days** by an S3 lifecycle rule. As of 2026-12-01 that rule was applied by hand and a redeploy may remove it; check the bucket after each deploy (see [Generated Chart Service API: Capture Data](generated-chart-service-api.md#capture-data)).

## 2. Untrusted song data is checked before use

Beat Saber maps from BeatSaver or local ZIP files are untrusted input.

- `aerobeat-web-vendor-beatsaver` inspects ZIPs with size and entry limits and verifies BeatSaver's map hash.
- `aerobeat-web-content-authoring` converts in a Web Worker and validates each result against a strict schema.
- `aerobeat-web-content` rechecks package, chart and audio hashes before any package plays. It rejects unknown fields, accessors and oversized data instead of trying to clean them up.
- Older package versions are not silently rewritten. They must be reimported.

The chart service applies the same rule. Every generated package must pass AeroBeat's real intake and converter, and a chart sanity check, before it is stored or served.

## 3. Embedding the game

`<aero-game>` can run inside a cross-origin iframe.

- The child page talks only to its immediate parent, at an exact origin.
- Commands require a versioned handshake first and are size-limited (64 KiB per message).
- Local files and audio never cross the iframe bridge.
- The game asks for the camera and fullscreen only after a user action inside the game.

The public site is served from a private S3 bucket through CloudFront. It sends a Content Security Policy and a strict referrer policy.

## 4. Public review pages

Review and staging builds are published under `https://www.aerobeat-workouts.com/review/`. **They are public on purpose.** Derrick decided this on 2026-12-01: AeroBeat is open source, and Derrick must be able to open review links on his Quest headset, which cannot reach the private agent network.

- Review pages hold only unreleased game builds and design demos. They contain no secrets and no athlete data.
- They call the same public API as the live game, with the same tier rules.
- The game deploy never touches `/review/`, and review publishes invalidate only their own paths.
- Review pages are tested under their own Content Security Policy. Making the site root's policy match it is an open item in the [Release Process](../operations/release-process.md#what-is-not-built-yet).

## 5. Accounts and payment

- **Sign-in** uses Amazon Cognito's hosted page with the authorization code flow and PKCE. The browser holds no client secret.
- **Tokens** are checked by the API on every request, locally against Cognito's public keys. Tiers and roles come from AeroBeat's own `aerobeat-athletes` table, not from anything the browser sends.
- **Athletes cannot raise their own tier or roles.** Only an admin route or a verified Stripe event changes a tier. A payment event never demotes an admin.
- **Payments** happen on Stripe-hosted pages. AeroBeat never sees card numbers. Webhooks are verified by signature with a 5-minute window.
- **Secrets** (Stripe keys, admin token) live in AWS Secrets Manager. They are never in a repo or in the browser.

## 6. The API

- **Rate limits:** API Gateway allows 20 requests per second with bursts of 50.
- **Allowances:** new songs are counted per athlete per day. YouTube requests are capped per athlete and overall per hour. Guests cannot pick songs or trigger generation.
- **Entitlements on downloads:** a chart package downloads only when the athlete is entitled to that song (today's daily, their library, the archive for paid athletes, or admin). Otherwise the answer is `403`.
- **CORS:** only the game's own origins and `localhost:5173` for development.
- **Takedowns:** an admin can remove a map and block it from being regenerated. Every takedown and restore is logged with who, when and why.
- **Error messages** use a fixed list of codes and never echo internal details.
- **Activity privacy:** plays and scores are stored per athlete. Anything shown to others (popular playlists, community totals) is counts only, never who played. A country with fewer than 50 athletes in the window is hidden, and athletes can stop their country being stored (`regionOptOut`).

### Curation actor headers

Playlist curation uses the admin routes with the shared admin token. Each call also sends `x-aerobeat-actor: curator` or `x-aerobeat-actor: reviewer`; without it the actor is `admin`. The server logs the actor on every status change and refuses an approval by the same actor that submitted the playlist.

This header is **self-declared**. It keeps honest agents apart and gives an audit trail. It does not authenticate them: anyone holding the admin token can claim either name. See [Playlists and curation](playlists-and-curation.md).

## 7. AWS footprint

- Every resource is named `aerobeat-*` and tagged `project=aerobeat`.
- The Lambda role can reach only AeroBeat's own tables, bucket and secrets.
- The agents that operate AWS use a policy that only allows changes to AeroBeat-tagged resources. GPU worker machines use a narrower identity that can only read and write the chart bucket and the `aerobeat-*` tables.
- Request logs are kept for 14 days.
- Song audio is deleted after generation. Audio sent back to an athlete (YouTube) expires within 24 hours.

## Known gaps

As of 2026-12-01:

- The legal pages were written by an agent and have not been reviewed by a lawyer.
- Sign-in emails come from Cognito's shared sender until Amazon SES is set up.
- Account deletion is by email request; there is no self-service button.
- **Scores are not verified.** `POST /v1/activity` records plays and scores that the game reports, and the server updates the athlete rating from them. Nothing checks that a submitted play really happened. Today scores only affect the athlete's own rating and anonymous totals. This will matter if leaderboards or rewards are added.
- **Curation actors are not authenticated** (see [Curation actor headers](#curation-actor-headers)).
- **The 90-day Capture Data rule** can be removed by a redeploy until the deploy script sets it.
- **Keeping the best run per song** beyond 90 days is promised in the privacy policy but not built; today every capture expires at 90 days.
