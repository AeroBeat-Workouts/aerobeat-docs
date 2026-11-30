# Security

AeroBeat's security rests on four rules. Camera data never leaves the device. Untrusted song data is checked before use. Accounts and payments go through providers that handle secrets for us. The AWS footprint is small and fenced off.

This page describes what is in place as of 2026-11-30. The Godot-era security plan (signed bakes, cloud validation sandboxes, mod.io curation, device fingerprinting) was not built; it is kept in the [archive](../archive/godot-era/architecture/security.md).

## 1. Camera and body data stay in the browser

- The camera stream, video frames and pose data are processed only in the browser. MediaPipe runs locally in a Web Worker.
- Nothing from the camera is uploaded: no video, images or pose coordinates.
- Public game snapshots, events and iframe messages carry only bounded plain data, such as scores and counts. They never carry frames, pixels, media streams or raw pose coordinates.
- Movement recordings for replay are stored in browser storage and are only exported when the athlete clicks **Download Data**.

## 2. Untrusted song data is checked before use

Beat Saber maps from BeatSaver or local ZIP files are untrusted input.

- `aerobeat-web-vendor-beatsaver` inspects ZIPs with size and entry limits and verifies BeatSaver's map hash.
- `aerobeat-web-content-authoring` converts in a Web Worker and validates each result against a strict schema.
- `aerobeat-web-content` rechecks package, chart and audio hashes before any package plays. It rejects unknown fields, accessors and oversized data instead of trying to clean them up.
- Older package versions are not silently rewritten. They must be reimported.

The chart service applies the same rule. Every generated package must pass AeroBeat's real intake and converter before it is stored or served.

## 3. Embedding the game

`<aero-game>` can run inside a cross-origin iframe.

- The child page talks only to its immediate parent, at an exact origin.
- Commands require a versioned handshake first and are size-limited (64 KiB per message).
- Local files and audio never cross the iframe bridge.
- The game asks for the camera and fullscreen only after a user action inside the game.

The public site is served from a private S3 bucket through CloudFront. It sends a Content Security Policy and a strict referrer policy.

## 4. Accounts and payment

- **Sign-in** uses Amazon Cognito's hosted page with the authorization code flow and PKCE. The browser holds no client secret.
- **Tokens** are checked by the API on every request, locally against Cognito's public keys. Tiers come from AeroBeat's own `aerobeat-athletes` table, not from anything the browser sends.
- **Athletes cannot raise their own tier.** Only an admin route or a verified Stripe event changes a tier. A payment event never demotes an admin.
- **Payments** happen on Stripe-hosted pages. AeroBeat never sees card numbers. Webhooks are verified by signature with a 5-minute window.
- **Secrets** (Stripe keys, admin token) live in AWS Secrets Manager. They are never in a repo or in the browser.

## 5. The API

- **Rate limits:** API Gateway allows 20 requests per second with bursts of 50.
- **Allowances:** new chart generations are counted per athlete per day. YouTube requests are capped per athlete and overall per hour. Guests cannot trigger generation.
- **CORS:** only the game's own origins and `localhost:5173` for development.
- **Takedowns:** an admin can remove a map and block it from being regenerated. Every takedown and restore is logged with who, when and why.
- **Error messages** use a fixed list of codes and never echo internal details.

## 6. AWS footprint

- Every resource is named `aerobeat-*` and tagged `project=aerobeat`.
- The Lambda role can reach only AeroBeat's own tables, bucket and secrets.
- The agents that operate AWS use a policy that only allows changes to AeroBeat-tagged resources.
- Request logs are kept for 14 days.
- Song audio is deleted after generation. Audio sent back to an athlete (YouTube) expires within 24 hours.

## Known gaps

- The legal pages were written by an agent and have not been reviewed by a lawyer.
- Sign-in emails come from Cognito's shared sender until Amazon SES is set up.
- Account deletion is by email request; there is no self-service button.
- There is no server-side check that a submitted score is genuine. Scores are local only today, so this does not matter yet. It will matter if leaderboards are added.
