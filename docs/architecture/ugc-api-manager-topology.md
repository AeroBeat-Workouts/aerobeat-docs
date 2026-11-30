# Browser API Manager (`aerobeat-web-api`)

`aerobeat-web-api` is the one place the browser game talks to the AeroBeat API. It knows who the athlete is, what tier they have, and how to call the API with their sign-in token attached.

It is built and tested as of 2026-11-30. The game does not use it yet.

## What it replaced

The Godot prototype planned an `aerobeat-tool-api` singleton (`AeroApiManager`). That singleton would have wrapped a mod.io community catalog (`aerobeat-vendor-modio`) and platform-store purchases of "premium workouts". This page used to describe that plan under the title "UGC API Manager Topology".

That plan was dropped:

- There is no mod.io catalog. Songs come from BeatSaver, local files and the chart generation service.
- There are no per-workout purchases. Payment is one subscription, AeroBeat Premium.
- The Godot singleton is replaced by a browser package with the same job.

The Godot-era page is in the [archive](../archive/godot-era/architecture/ugc-api-manager-topology.md).

## The idea that carried over

**Product code talks to one AeroBeat-shaped manager. The manager talks to vendors through interfaces.** No game package imports a Cognito or Stripe SDK. Swapping a vendor means changing one constructor argument.

```mermaid
flowchart LR
  G["Game (aerobeat-web-assembly)"] -. planned .-> M["aerobeat-web-api"]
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
api.athlete;                // {athleteId, email, tier: "free" | "paid" | "admin"} or null
api.onChange((a) => render(a));
api.signIn({ provider: "Google" });   // or api.signIn() for email and password
api.signOut();
api.subscribe();            // go to the Stripe payment page (URL comes from the API)
api.manageBilling();        // go to the Stripe billing portal
await api.request("/v1/requests", { body: { provider: "beatsaver", mapId: "3a5d4" } });
```

- `athlete` comes from `GET /v1/me`, so it reflects AeroBeat's own record, not the sign-in token.
- `request()` attaches the token when signed in. API errors become `AeroApiError` with the published `code`, `status` and `retryable`.
- The default API base is `https://api.aerobeat-workouts.com`.

## The sign-in interface

`aerobeat-web-api` accepts any object with four methods:

| Method | Job |
| :--- | :--- |
| `beginSignIn({provider?})` | Send the browser to the sign-in page. |
| `completeSignIn(url)` | Finish the redirect back to `/auth/callback`. |
| `getToken()` | Return a current ID token, refreshing it if needed, or `null`. |
| `signOut()` | Revoke the session and clear local tokens. |

`aerobeat-web-vendor-cognito` implements it with Cognito's hosted page and the authorization code flow with PKCE. No secret is stored in the browser.

There is no browser payment vendor. Checkout and the billing portal are Stripe pages whose URLs come from the API.

## Testing

- `npm test` runs unit tests with fakes.
- `npm run test:browser` runs real Chromium against the real hosted sign-in page and the live API, using a throwaway athlete. It needs the `aerobeat` AWS profile.
- `npm run testpage` serves a manual sign-in page at `http://localhost:5173`.

## Next step

Wire `aerobeat-web-api` into `aerobeat-web-assembly`: a sign-in button, the athlete's tier, Subscribe and Manage billing, and requesting generated charts. That work belongs to the AeroBeat game integration and has not started.

See also: [Account, Identity, and Entitlements](account-identity-and-entitlements.md) and [Backend API](backend_api.md).
