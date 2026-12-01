# Account, Identity, and Entitlements

AeroBeat owns its athlete records. Sign-in and payment providers are plugged in behind AeroBeat interfaces. Neither of them decides who an athlete is on AeroBeat or what plan they have.

This page describes what is built as of 2026-11-30. The earlier Godot-era strategy (mod.io catalog, platform-store purchases of "premium workouts", `aerobeat-tool-api`) was dropped; it is kept in the [archive](../archive/godot-era/architecture/account-identity-and-entitlements.md).

## Terms

- **Athlete:** a person with an AeroBeat account.
- **Identity:** a proven sign-in from a provider, written as `<provider>:<id>`, for example `cognito:<sub>`. One athlete can have several.
- **Tier:** what an athlete may do. One of `free`, `paid` or `admin`. Someone who is not signed in is a **guest**.
- **Entitlement:** a right that comes from the tier, such as the daily number of new charts.

## Who owns what

| Thing | Owner | Where |
| :--- | :--- | :--- |
| Athlete id, tier, linked identities, email, billing reference | AeroBeat | DynamoDB table `aerobeat-athletes` |
| Proving "this request comes from identity X" | Sign-in provider (Amazon Cognito today) | `aerobeat-vendor-cognito`, `aerobeat-web-vendor-cognito` |
| Taking payment, reporting "this athlete is or is not subscribed" | Payment provider (Stripe today) | `aerobeat-vendor-stripe` |
| Deciding what a tier allows | AeroBeat | `aerobeat-bsgen-service/src/domain/admission.js` |

Swapping either vendor keeps every athlete and their plan. The service code (`aerobeat-bsgen-service`) names no vendor. It talks to three interfaces in `src/seams/accounts.js`:

- **`IdentityProvider`:** turns a bearer token into a verified identity, or nothing.
- **`AthleteStore`:** finds or creates athletes, reads them, and sets tier and billing reference.
- **`BillingProvider`:** opens checkout and the billing portal, and verifies payment events. It reports whether an athlete is entitled to paid; it never sets a tier itself.

`aerobeat-vendor-aws/src/lambda.js` plugs Cognito, Stripe and the DynamoDB athlete store into those interfaces for the deployed API.

## Sign-in

- **Provider:** Amazon Cognito user pool `aerobeat-athletes`, app client `aerobeat-game`.
- **Methods:** email and password, or Google.
- **Flow:** Cognito's hosted sign-in page, authorization code with PKCE. No secret is stored in the browser.
- **Domain:** the sign-in page is on Cognito's own address (`aerobeat-workouts.auth.us-east-1.amazoncognito.com`). Moving it to `auth.aerobeat-workouts.com` is deferred.
- **Email:** Cognito's built-in sender for now. Sending from `@aerobeat-workouts.com` (Amazon SES) is planned before a public launch.

On each API request, the service checks the Cognito ID token locally against Cognito's public keys. It maps the identity to an athlete. A first sign-in creates a new athlete on the `free` tier. The tier is then read from `aerobeat-athletes`, not from the token, so a tier change applies on the athlete's next request.

## Tiers

> **Superseded (2026-12-01):** tiers v2 replaced the table below. Guests and free athletes play the daily playlist; paid athletes get a library (12 new songs a day), the playlist archive and For You. See [Generated Chart Service API: Tiers](generated-chart-service-api.md#tiers).

| | Guest | Free | Paid | Admin |
| :--- | :--- | :--- | :--- | :--- |
| Play cached (already generated) charts | yes | yes | yes | yes |
| New chart generations per day | none | 3 | 50 | unlimited |
| Queue priority | n/a | normal | higher | highest |
| YouTube songs (experimental) | no | no | up to 10 per hour | unlimited |
| Playlists and batch upload (planned) | no | no | yes | yes |

Tiers change limits and priority. They never change which code runs. Numbers come from `src/domain/admission.js` and may change; the game should show limits from the API rather than hard-coding them.

BeatSaver import and play in the browser need no account at all.

## Payment

- **Seller:** Gambit Games LLC. AeroBeat is a product of that company.
- **Product:** "AeroBeat Premium", $5 per month, no trial. Renews until cancelled.
- **Provider:** Stripe, in live mode. Keys live in AWS Secrets Manager.

How it works:

1. A signed-in athlete asks the API for checkout. The API returns a Stripe-hosted payment page.
2. After payment, Stripe sends a signed event to the API. The API sets the athlete to `paid`.
3. The athlete manages or cancels through the Stripe billing portal, also opened through the API.
4. When a subscription ends, Stripe's event sets the athlete back to `free`.

A payment event never demotes an admin. Events for deleted accounts are acknowledged and ignored. There is no browser Stripe package; the browser only opens the pages the API returns.

## Admin

- Derrick's account is `admin`.
- An admin can set any athlete's tier with `POST /v1/admin/athletes/:athlete/tier`, by athlete id or email, with a required reason.
- A separate admin bearer token, stored in Secrets Manager, still works for operations scripts.

## In the browser

`aerobeat-web-api` is the game's single manager for identity, entitlements and API calls. It replaces the Godot-era idea of an `aerobeat-tool-api` / `AeroApiManager` singleton. See [Browser API Manager](ugc-api-manager-topology.md).

The game does not show sign-in, Subscribe or Manage billing yet. Those buttons are the next integration step.

## Data and privacy

- Camera video and pose data never leave the device.
- The server stores the athlete's email, tier, linked identities, Stripe customer reference and usage counts.
- Song library, settings and scores stay in the browser.
- The [privacy policy](https://www.aerobeat-workouts.com/legal/privacy/) and [terms](https://www.aerobeat-workouts.com/legal/terms/) describe this for athletes.

## Not built yet

- Game UI for sign-in, Subscribe and Manage billing.
- Account deletion beyond an email request.
- More sign-in providers (Apple, Discord), if wanted.
- Progression systems that would hang off the athlete record (Workout Points, profile, streaks). These remain design ideas in the Game Design section.
