# Account, Identity, and Entitlements

AeroBeat owns its athlete records. Sign-in and payment providers are plugged in behind AeroBeat interfaces. Neither of them decides who an athlete is on AeroBeat or what plan they have.

Entitlement status was checked against service source and owner plans on 2026-12-03. The adopted Free/Pro transition below is not a shipped entitlement change; other dated implementation notes retain their stated dates. Exact routes and payloads are in the [Generated Chart Service API](generated-chart-service-api.md). The earlier Godot-era strategy (mod.io catalog, platform-store purchases of "premium workouts", `aerobeat-tool-api`) was dropped; it is kept in the [archive](../archive/godot-era/architecture/account-identity-and-entitlements.md).

## December 6 source change — not a live entitlement assertion

The approved 0.1.4 service slice makes public music, released archive/For You and ordinary Flow free, including anonymous cached and uncached requests. Guest Library uses eligible public catalog songs, never another athlete's private picks. Signed-in selections still persist to that athlete's own Library. Public requests keep normal queue priority without daily song quotas; private uploads/shares, copyright removals, age/standing checks and resource safeguards remain protected.

Premium follows an **explicit requested recipe**: Boxing, lane changes, knees or other musical variants. Explicit Flow/off/no-knees is free. An omitted/null selection retains the historical dual Flow+Boxing bundle/cache identity and is not itself an explicit paid selection; requests are not silently converted to Flow. BeatSaver audio stays provider-streamed and the shared audio store remains off.

The [completed server slice](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/.plans/archive/2026-12-06-guest-flow-server.md) records 418 source checks and 20 real loopback HTTP checks, including corrected stale catalog metadata and authenticated Library persistence. This is source/local-built acceptance only. The owning API/integration flow must deploy the scoped changes and prove the real guest journey; do not apply this table of future behavior to stable 0.1.2 or infer that the full coupled Home/Boxing transition shipped.

## Terms

- **Athlete:** a person with an AeroBeat account.
- **Identity:** a proven sign-in from a provider, written as `<provider>:<id>`, for example `cognito:<sub>`. One athlete can have several.
- **Tier:** what an athlete may do. One of `free`, `paid` or `admin`. Someone who is not signed in is a **guest**.
- **Role:** a capability flag separate from the tier: `admin` or `dev`. A `dev` role turns on the game's developer settings without paid or admin access.
- **Entitlement:** a right that comes from the tier, such as the number of new songs a day.

## Who owns what

| Thing | Owner | Where |
| :--- | :--- | :--- |
| Athlete id, tier, roles, preferences, linked identities, email, billing reference | AeroBeat | DynamoDB table `aerobeat-athletes` |
| Athlete rating (skill estimate per mode and input) | AeroBeat | DynamoDB table `aerobeat-meta`; see [Athlete score](athlete-score.md) |
| Proving "this request comes from identity X" | Sign-in provider (Amazon Cognito today) | `aerobeat-vendor-cognito`, `aerobeat-web-vendor-cognito` |
| Taking payment, reporting "this athlete is or is not subscribed" | Payment provider (Stripe today) | `aerobeat-vendor-stripe` |
| Deciding what a tier allows | AeroBeat | `aerobeat-bsgen-service` (tier rules and server settings) |

Swapping either vendor keeps every athlete and their plan. The service code (`aerobeat-bsgen-service`) names no vendor. It talks to three interfaces in `src/seams/accounts.js`:

- **`IdentityProvider`:** turns a bearer token into a verified identity, or nothing.
- **`AthleteStore`:** finds or creates athletes, reads them, and sets tier, roles, preferences and billing reference.
- **`BillingProvider`:** opens checkout and the billing portal, and verifies payment events. It reports whether an athlete is entitled to paid; it never sets a tier itself.

`aerobeat-vendor-aws/src/lambda.js` plugs Cognito, Stripe and the DynamoDB stores into those interfaces for the deployed API.

## Sign-in

- **Provider:** Amazon Cognito user pool `aerobeat-athletes`, app client `aerobeat-game`.
- **Methods:** email and password, or Google.
- **Flow:** Cognito's hosted sign-in page, authorization code with PKCE. No secret is stored in the browser.
- **Domain:** the sign-in page is on Cognito's own address (`aerobeat-workouts.auth.us-east-1.amazoncognito.com`). Moving it to `auth.aerobeat-workouts.com` is deferred.
- **Email:** Cognito's built-in sender for now. Sending from `@aerobeat-workouts.com` (Amazon SES) is planned before a public launch.

On each API request, the service checks the Cognito ID token locally against Cognito's public keys. It maps the identity to an athlete. A first sign-in creates a new athlete on the `free` tier. The tier is then read from `aerobeat-athletes`, not from the token, so a tier change applies on the athlete's next request.

`GET /v1/me` returns the athlete's tier, roles, `devMode`, preferences and whether Capture Data is on. `PUT /v1/me/prefs` changes the athlete's own preferences: `captureOptOut` (stop Capture Data) and `regionOptOut` (never store their country).

## Tiers

### Current implemented rules

Tiers remain `free`, `paid` and `admin`; Pro is the proposed product label, not a new identity type.

- **Guests and free athletes** can play today's daily; existing archive and For You API reads remain paid/admin-only. The free new-pick cap defaults to zero.
- **Paid athletes** (currently AeroBeat Premium) get up to 12 new library picks/day by default, the released curated archive and the existing For You archive selections.
- **My Music** upload/creation defaults remain paid-only: free defaults are zero songs, bytes and playlists; paid defaults are 500 songs, 3 GiB and 50 playlists. Stored settings can override these values. Authorized friend-share recipients may be free; this is private sharing, not public discovery.
- **Fixed difficulty activity** requires exactly the `paid` tier in the current handler, including for an admin-tier caller. It preserves adaptive rating state. The backend owner records installed proof; the client Options pickup belongs to the in-flight 0.1.3 work, not a claim that the full new offer shipped.
- **Boxing** has not moved behind the proposed Pro gate. Do not lock it early merely because the transition direction was adopted.
- **Admins** have effectively unlimited default pick limits and access to admin routes; that does not override every feature-specific check.

### Adopted Free/Pro transition — not shipped

Derrick adopted the direction on December 3: stop new company curation, keep existing scheduled originals serving, and cancel the undeployed shared song store. Replacement Home discovery, broader public music access, free bounded uploads/creation and Pro Boxing form a separate transition. **Boxing and the replacement Home must ship together**, after design/release approval; no version or date is promised here.

A later For You plan records approval to begin an automatic workout composer and a future five-saved-playlist free allowance with no Pro playlist-count cap. That is not unlimited uploads/storage, nor evidence that those gates are deployed. The wider transition design and exact release remain separate approval points. Existing free friends, private ownership/sharing, safety restrictions, capture consent and retention must be preserved.

The proposal is risk reduction, not a legal guarantee. Counsel must review actual content flows and the new billing offer; algorithmic discovery or free music alone does not establish safe-harbor eligibility.

Sources: [transition plan](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/main/.plans/2026-12-03-safe-harbor-execution.md), [qualified pitch](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/main/.plans/2026-12-03-safe-harbor-pitch.md), [For You plan](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/.plans/2026-12-03-for-you-workouts.md), and current service [admission](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/src/domain/admission.js), [music limits](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/src/domain/music.js), [handler gates](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/src/api/handler.js) and [pick defaults](https://github.com/AeroBeat-Workouts/aerobeat-bsgen-service/blob/main/src/local/settings-picks.js).

The full table, including activity, rating and Capture Data rights, is in [Generated Chart Service API: Tiers](generated-chart-service-api.md#tiers). How playlists are made is in [Playlists and curation](playlists-and-curation.md).

Tiers change limits and priority. They never change which code runs. Every number is a server setting that an admin can change without a release, so the game must read limits from the API rather than hard-code them.

BeatSaver import and play in the browser need no account at all.

## Payment

- **Seller:** Gambit Games LLC. AeroBeat is a product of that company.
- **Product:** "AeroBeat Premium", $5 per month, no trial. Renews until cancelled. Promotion codes are accepted.
- **Provider:** existing Stripe live-mode integration; keys live in AWS Secrets Manager. This page does not verify current checkout availability or authorize billing under the new offer. The transition owner must establish payment state and obtain the required review before changing offer/copy or billing.

How it works:

1. A signed-in athlete asks the API for checkout. The API returns a Stripe-hosted payment page.
2. After payment, Stripe sends a signed event to the API. The API sets the athlete to `paid`.
3. The athlete manages or cancels through the Stripe billing portal, also opened through the API.
4. When a subscription ends, Stripe's event sets the athlete back to `free`.

A payment event never demotes an admin. Events for deleted accounts are acknowledged and ignored. There is no browser Stripe package; the browser only opens the pages the API returns.

## Admin

- Derrick's account is `admin`.
- An admin can set any athlete's tier (`POST /v1/admin/athletes/:athlete/tier`) or roles (`POST /v1/admin/athletes/:athlete/roles`), by athlete id or email, with a required reason.
- Admin routes are gated by the `admin` **tier**, not the `admin` role.
- A separate admin bearer token, stored in Secrets Manager, still works for operations scripts.

## In the browser

`aerobeat-web-api` is the game's single manager for identity, entitlements and API calls. It replaces the Godot-era idea of an `aerobeat-tool-api` / `AeroApiManager` singleton. See [Browser API Manager](ugc-api-manager-topology.md).

As of 2026-12-01 the game does not show sign-in, Subscribe or Manage billing yet. The menu integration build calls the playlist API, but sign-in is not wired into it.

## Data and privacy

- Camera video and images never leave the device.
- The server stores the athlete's email, tier, roles, preferences, linked identities, Stripe customer reference and usage counts.
- For signed-in athletes it also stores play activity (songs played, scores, mode and input), the athlete rating, and the songs in their library.
- A play may carry the athlete's country, used for community totals by country (`GET /v1/community`). A country with fewer than 50 athletes in the window is hidden. With `regionOptOut` the country is never stored.
- **Capture Data** (recorded head and hand positions in VR, or body landmarks from the camera; never video) is on for signed-in athletes unless they opt out. The API and storage are live; the game recorder is planned. Files are meant to expire after 90 days. See [Athlete score](athlete-score.md#capture-data-motion-capture-per-run).
- Guests send nothing; their settings, scores and rating stay in the browser.
- The [privacy policy](https://www.aerobeat-workouts.com/legal/privacy/) and [terms](https://www.aerobeat-workouts.com/legal/terms/) describe this for athletes.

## Not built yet

As of 2026-12-01:

- Game UI for sign-in, Subscribe and Manage billing.
- The game's Capture Data recorder and opt-out switch (the API side is live).
- Keeping each athlete's best run per song beyond 90 days.
- Account deletion beyond an email request.
- More sign-in providers (Apple, Discord), if wanted.
- Progression systems beyond the athlete rating (Workout Points, profile, streaks). These remain design ideas in the Game Design section.
