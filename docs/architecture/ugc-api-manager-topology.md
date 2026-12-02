# Browser API Manager (`aerobeat-web-api`)

`aerobeat-web-api` is the one place the browser game talks to the AeroBeat API. It knows who the athlete is, what tier they have, and how to call the API with their sign-in token attached.

As of 2026-12-01 it is built and tested against the live API. The live game (0.0.158) does not use it yet. The menu integration build (branch `menu-integration`, review build only) does: see [Where the game uses it](#where-the-game-uses-it).

The file name still says "ugc" for old links; the page title is the current name.

## What it replaced

The Godot prototype planned an `aerobeat-tool-api` singleton (`AeroApiManager`). That singleton would have wrapped a mod.io community catalog (`aerobeat-vendor-modio`) and platform-store purchases of "premium workouts". This page used to describe that plan under the title "UGC API Manager Topology".

That plan was dropped:

- There is no mod.io catalog. Songs come from BeatSaver, local files, the chart generation service and AeroBeat's own daily playlists.
- There are no per-workout purchases. Payment is one subscription, AeroBeat Premium.
- The Godot singleton is replaced by a browser package with the same job.

The Godot-era page is in the [archive](../archive/godot-era/architecture/ugc-api-manager-topology.md).

## The idea that carried over

**Product code talks to one AeroBeat-shaped manager. The manager talks to vendors through interfaces.** No game package imports a Cognito or Stripe SDK. Swapping a vendor means changing one constructor argument.

```mermaid
flowchart LR
  G["Game (menu integration build)"] --> M["aerobeat-web-api"]
  M -- "SignInProvider interface" --> C["aerobeat-web-vendor-cognito"]
  M -- "fetch with token" --> API["api.aerobeat-workouts.com"]
  C --> COG["Cognito hosted sign-in"]
  API -- "checkout / portal URLs" --> M
```

## What it offers

```js
import { createCognitoSignIn, AEROBEAT_COGNITO } from "@aerobeat/web-vendor-cognito";
import { createAeroWebApi } from "@aerobeat/web-api";

const api = createAeroWebApi({ signIn: createCognitoSignIn({ ...AEROBEAT_COGNITO,
  redirectUri: `${location.origin}/auth/callback`, logoutUri: `${location.origin}/` }) });

await api.ready();          // finish a sign-in redirect if this page load is one; load the athlete
api.athlete;                // {athleteId, email, tier, roles, devMode, capture} or null
api.onChange((a) => render(a));
api.signIn({ provider: "Google" });   // or api.signIn() for email and password
api.signOut();
api.subscribe();            // go to the Stripe payment page (URL comes from the API)
api.manageBilling();        // go to the Stripe billing portal

await api.postPlay({ song, ratingKey, sections, durationSec, completed, punches, region }); // POST /v1/activity
await api.getRating();      // also claimGuestRating(ratings), getRatingHistory(90)
await api.uploadCapture(gz, meta);    // also listCaptures(map), captureDownloadUrl(id), setCaptureOptOut(bool)

await api.request("/v1/picks", { method: "POST", body: { provider: "beatsaver", mapId: "3a5d4", via: "daily" } });
```

- `athlete` comes from `GET /v1/me`, so it reflects AeroBeat's own record, not the sign-in token.
- `browserRegion()` guesses the athlete's country from the browser's language settings, for community totals. The game should not send it when the athlete opted out (`regionOptOut`).
- Signed out, `postPlay` and `getRating` send nothing and return `null`, because guests keep their rating in the browser.
- `request()` attaches the token when signed in. API errors become `AeroApiError` with the published `code`, `status` and `retryable`.
- The default API base is `https://api.aerobeat-workouts.com`.

There are no named helpers for picks, library, playlists, community totals or the `regionOptOut` preference yet. Call those routes through `request()`. Every route is in the [Generated Chart Service API](generated-chart-service-api.md).

## The sign-in interface

`aerobeat-web-api` accepts any object with four methods:

| Method | Job |
| :--- | :--- |
| `beginSignIn({provider?})` | Send the browser to the sign-in page. |
| `completeSignIn(url)` | Finish the redirect back from the sign-in page. |
| `getToken()` | Return a current ID token, refreshing it if needed, or `null`. |
| `signOut()` | Revoke the session and clear local tokens. |

`aerobeat-web-vendor-cognito` implements it with Cognito's hosted page and the authorization code flow with PKCE. No secret is stored in the browser.

There is no browser payment vendor. Checkout and the billing portal are Stripe pages whose URLs come from the API.

## Where the game uses it

As of 2026-12-01, the `menu-integration` branch of `aerobeat-web-assembly` (checkout `aerobeat-web-assembly-menu-integration`, folder `src/integration/`) is the only game build that calls the API. It is published for review at `https://www.aerobeat-workouts.com/review/integration/`; it is not the live game.

| What | API calls | State |
| :--- | :--- | :--- |
| Sign-in in Settings (`auth.js`) | `aerobeat-web-api` with the Cognito provider; `GET /v1/me` for the tier | Built on the branch |
| VR headset sign-in (`device-sign-in.js`) | A device code: the headset shows a code and QR code, and the athlete approves on `/link/` in a phone or computer browser | Built on the branch, as an adapter in front of `aerobeat-web-api` |
| Daily playlist on the home screen (`api-content.js`) | `GET /v1/playlists/daily`, no token needed | Built on the branch |
| Paid extras | `GET /v1/playlists` (archive), `GET /v1/playlists/mine` (For You); locked for guests and free athletes | Built on the branch |
| Starting a playlist song | `POST /v1/picks` with `via`, then `GET /v1/maps/:provider/:mapId/package` | Built on the branch |
| Recording plays | `POST /v1/activity` (`playlist_play`, `song_play`) | Built on the branch, signed in only |
| Privacy settings | `PUT /v1/me/prefs` for `captureOptOut` and `regionOptOut` | Built on the branch |

Two parts do not go through `aerobeat-web-api` yet:

- **Content calls** use a small client in `api-content.js`, which gets its token from the same sign-in.
- **VR device sign-in** lives in the integration build, because `aerobeat-web-api` has no device flow or custom session token yet.

Not wired yet: Subscribe and Manage billing buttons, the rating display, and the Capture Data recorder.

## Testing

- `npm test` runs unit tests with fakes.
- `npm run test:browser` runs real Chromium against the real hosted sign-in page and the live API, using a throwaway athlete. It needs the `aerobeat` AWS profile.
- Live scripts in `scripts/` check the rating, capture and device sign-in calls against the deployed API.
- `npm run testpage` serves a manual sign-in page at `http://localhost:5173`.
- The integration build's own journeys are `npm run test:e2e-integration` and `npm run test:e2e-integration-api`. See [Testing Strategy](testing.md).

## Next step

- Move the integration build's content calls and device sign-in into `aerobeat-web-api` (named helpers for picks, library, playlists, community and prefs; a device flow in the provider).
- Add Subscribe and Manage billing to the game UI.
- Ship the menu integration build as the game, through the [Release Process](../operations/release-process.md). That needs Derrick's approval.

See also: [Account, Identity, and Entitlements](account-identity-and-entitlements.md) and [Backend API](backend_api.md).
