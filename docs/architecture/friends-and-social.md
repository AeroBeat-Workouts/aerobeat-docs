# Friends and Social

AeroBeat's social features are built for **encouragement, not ranking**. Friends see each
other's workouts, streaks, weekly minutes and playlist bests, and cheer each other with emoji.
There are no ranked boards, no position numbers and no global top-athletes list.

The core social snapshot below is dated **2026-12-02**. The **December 4** addition covers
opt-in numeric Friends ghosts and account achievements from current source and dated
operator evidence, not a claim of current production deployment or shipped game controls.

## Status at a glance

Each part is marked with one of three states:

- **Built (server):** implemented in `aerobeat-bsgen-service`; this does not by itself mean
  a screen is available in the published game. Deployment is through `aerobeat-vendor-aws`.
  The age-correction plan records a live API check; the newer email renderer is source-built,
  not evidence of live delivery.
- **Menu integration:** reported in the game integration work, not independently verified in
  the published game by this documentation pass.
- **Planned:** not established as available in the game.

The descriptions below explain server behavior and the intended athlete flow, not a claim
that the public game already exposes every control. Email and SMS sending remain **OFF**.

| Part | State |
| :--- | :--- |
| Age step and repeat corrections, handle, friend code, share switches | Built (server); correction flow live API-verified, game UI not established here |
| Friend requests, invites, remove, block, reports, admin moderation | Built (server) |
| Summaries, weekly card, playlist bests, feed, reactions, news lines | Built (server) |
| Self-service delete of all friends data | Built (server) |
| Trend charts data (paid) | Built (server) |
| Notification settings, SMS opt-in with consent proof, quiet hours, caps, email unsubscribe | Built (server), **sending switched off** |
| Friends and notification calls in the `aerobeat-web-api` client | Built (client library), not yet called by the game |
| Finished-playlist event from the game (needed for playlist bests) | Server built; prior snapshot was start-only with completion planned for 0.1.1. Current published-game status unverified |
| Two-sided referral (friend's trial, inviter's credit, nightly job) | Built (server) |
| Community totals, 50-athlete country floor, country opt-out | Built (server) |
| "Show my country" switch in Settings → Privacy | Menu integration; published UI not reverified here |
| Headset sign-in by device code (needed for friends in VR) | Built (server), menu integration; published UI not reverified here |
| Home friends card, Friends tab, VR code keypad and QR, Playlist detail and Results friend lines | Planned |
| Notifications settings screen, in-game alert dot | Planned |
| Branded HTML/plain-text email, current-rule checks, permanent suppression handling | Built (server); **sending OFF**, no delivered-email claim |
| Email delivery (Amazon SES) and SMS delivery (toll-free number) | Sending OFF; provider readiness and enablement are separate operational gates |
| STOP/HELP handling from the SMS provider | Planned: the server logic exists, but nothing calls it yet |
| Reactions and weekly email digests | Planned: the switches exist, nothing produces the digests |
| Privacy policy text for friends, age, SMS and referral | Done: live, effective 2026-12-02 (see [Privacy](#privacy-and-opt-outs)) |
| Health-app sync (Apple Health, Health Connect, Google Health API) | Planned, deferred |
| Community challenges | Future idea, not approved |
| Per-run numeric Friends ghosts | Backend contract; dated installed API/storage proof, not current production/game acceptance |
| Account achievements and reward-theme ownership | Backend contract; dated installed API proof, actual game earning/equip acceptance separate |

The design is `aerobeat-web-assembly/.plans/2026-12-01-friends-design.md`. The routes are in
[Generated Chart Service API](generated-chart-service-api.md#friends). Where the plan and
the code differ, this page describes the code and lists the differences at the end.

## Opt-in Friends ghosts

A **ghost** is a completed numeric movement recording that a friend can replay alongside
an exactly compatible run. It is not a video, audio file, public leaderboard or diagnostic
Capture Data export. This December 4 section describes the backend contract; game controls
and rendering have separate acceptance.

1. **Choose to share that run.** The owner explicitly consents for each completed recording.
   Capture Data opt-in and score sharing do **not** authorize ghost sharing. A free athlete
   can be an owner; publishing requires valid teen/adult age, Friends on and unrestricted
   standing. Supported numeric files retain their configuration/calibration.
2. **Upload, then publish.** The client uploads the declared number of bytes to a private
   URL, then finalizes. The server checks the actual camera-v2 or XR-v1 file, with a 10 MiB
   compressed cap, before making it discoverable. Retrying the same run uses the same
   request ID; changed data needs a new one.
3. **Find an exact compatible friend.** The consumer must currently be paid/admin. Both
   participants need valid age, enabled/unrestricted Friends, mutual current friendship
   and no block. Matching includes the chart/package, scoring identity, modifiers, input
   kind and game setup; there is no guessed fallback. Discovery returns metadata, not
   movement URLs. Download authorization rechecks current access, not an earlier result.
4. **Keep owner control.** The owner can list pending/published non-withdrawn recordings
   after reload, downgrade or Friends off, then withdraw a run. The owner can also read
   published recordings without retaining paid status. Withdrawal stops new discovery and
   download authorization; an upload retry cannot re-enable it.

**One-hour limit, not instant recall:** already issued private URLs remain usable until
normal one-hour expiry; downloaded data cannot be recalled. Withdrawal keeps the bytes
for those issued URLs. Deleting only Friends data, including an admin Friends reset,
retains private owner recordings while friend access stops. Actual account removal
instead withdraws indexed runs, deletes pending/published objects and full metadata,
and retains only an opaque ghost-ID withdrawal timestamp. The under-13 handler invokes
this cleanup; other account-removal adapters must explicitly do so. Outstanding PUT grants
also keep their normal expiry; there is no new per-URL revocation policy.

Routes, exact compatibility fields and errors belong in the
[Friends ghosts API contract](generated-chart-service-api.md#friends-ghosts).
The service README's backend-candidate wording is not deployment evidence. Later archived
vendor plans record 54 installed API/storage assertions and 36 cleanup checks on frozen
service `87ddd2b` / vendor `88a7813`, using synthetic numeric camera bytes. Those dated
results do not establish today's production baseline, real gameplay rendering, a live XR
trial or an elapsed-hour expiry test. This documentation pass made no live changes.

## Account achievements

Achievements belong to the account, not its Friends profile. Only actual scored workout
completion can earn: opening the collection, a preview/Test, a recorded replay, a start,
an abandoned/partial run or a per-song event cannot award. Each new exercise run gets a
new completion ID; retries keep the same ID and first server timestamp. There is no
minimum score/duration threshold or claim that client-reported completion proves exercise.

Free and paid athletes earn equally. Earned theme ownership survives downgrade, but only
current paid/admin athletes can equip reward themes. Friends-only deletion retains awards;
actual account deletion clears them. Historical Aero ownership is not guessed from old
browser state. See the [achievement API contract](generated-chart-service-api.md#account-achievements)
and [theme earning/equip rules](themes-and-theme-kit.md#achievement-rewards-earning-versus-equipping-december-4).
The vendor plan records 82 installed API assertions on `4690541` / `1a81875`; this does not
establish current production state or complete normal game earning/theme acceptance.

## Who can use friends

- **Signed-in athletes only.** Friends are free for every tier; they are a reason to create an
  account. Guests can still play and see community totals.
- **Age can be corrected.** At account setup, the client must collect a birth **month and
  year** before enabling social features. The server also accepts repeat answers later; this
  is not a one-shot step. Only the **age band** is kept: `adult`, or `teen` (13–17) with an
  `adultFrom` month. The submitted birth month/year are never retained. Because the day is
  unknown, the service treats an age threshold as reached in the month after the birth month.
  This describes the API flow, not proof of a shipped age-entry or correction screen.
- **Under 13: no account.** The service deletes the sign-in account and creates no social
  record. The athlete can keep playing as a guest.
- Until the age is answered, friends and notification routes answer `403 age_required`, and
  `GET /v1/me` returns `ageRequired: true`.
- **Teens get locked defaults.** "Locked" means the athlete can't turn the setting on until they
  turn 18:
    - handle search is off (friend codes and invite links still work);
    - athlete score sharing is off;
    - SMS is not offered;
    - email is sent only for friend requests, and the other email switches can't be turned on;
    - they can invite friends but earn no referral reward.
- A teen becomes an adult automatically at the stored month. The locks lift, but sharing and
  notification choices do not turn back on automatically.

### Correcting an age answer

1. The signed-in client submits the corrected month/year through the
   [age and profile contract](generated-chart-service-api.md#age-and-own-profile).
2. A repeat answer preserves the handle, friend code, existing profile identity and choices,
   except where teen safety must override them. It does not reset athlete preferences.
3. An adult-to-teen correction immediately turns handle search and score sharing off and locks
   them. It cancels active **and pending** SMS opt-in, while keeping the existing consent proof.
   All social email other than friend requests is turned off; an existing friend-request
   email opt-out stays off too. Queued alerts recheck the current age rules before sending.
4. Correcting back to adult lifts the locks without opting the athlete back into sharing,
   email or SMS. A new SMS opt-in is required if they want texts again.
5. An under-13 correction follows account removal, including the social profile, unique
   handle/code keys and friend graph. Guest play remains available.

Band changes use the existing social audit log: old band, new band and time, not the submitted
birth month/year. Same-band repeats are accepted too. The backend plan records a 15/15 live API
regression check for this flow; browser acceptance belongs to the game integration owner.

## Handles and friend codes

- A **handle** is 3–16 letters, digits or underscores plus a random 4-digit number, shown as
  `sam#4821`. Athletes are only ever shown by handle, never by real name.
- The athlete chooses it; it is never pre-filled from the email or Google name. It is checked
  against a blocked-word list and can be changed once every 30 days.
- An admin can reset an offensive handle to `athlete#<number>`. The old name stays reserved so
  it can't be reused.
- A **friend code** is 6 characters with no look-alikes (no 0/O or 1/I/L), shown as `K7QM-2P`.
  The athlete can make a new one at any time; the old one stops working.

## Adding friends

There are three ways to add a friend. Every way ends in a **request** that the other athlete
accepts or declines.

| Way | How it works |
| :--- | :--- |
| Friend code | Type the other athlete's code. |
| Invite link | `aerobeat-workouts.com/f/<token>`. Each link lasts 7 days and works 10 times. The link also carries the referral (below). |
| Handle search | Exact match on the full `name#1234`; one result or none. Adults only, and only finds adults who left search on. |

Rules:

- If both athletes send each other a request, they become friends straight away.
- Requests expire after 30 days.
- **Blocks are invisible.** A request to someone who blocked you, or who has Friends turned
  off, answers "sent" and is silently dropped. Unknown and blocked codes give the same answer.
- Blocking also removes the friendship, any requests and all reactions between the two
  athletes. Removing a friend is silent and removes their reactions too.
- **Limits** (all server settings): 100 friends, 20 pending outgoing requests, 30 requests a
  day, 10 code or handle lookups a minute, 200 reactions a day, 20 reports a day.
- **Reports** use a fixed list of reasons: offensive handle, harassment, cheating. Admins see
  a queue and can close reports, reset handles, or remove an athlete's social data.

## What friends see

Each athlete keeps one **summary**, updated every time they record a play. Friends read only
this summary, filtered by the owner's share switches. Every category is on by default and can
be turned off.

| Category | What friends see |
| :--- | :--- |
| Workouts | The last 20 workouts: playlist or song, minutes, points, and "today", "this week" or "earlier" |
| Streak | Days in a row with at least one finished song; 0 once a day is missed |
| Weekly minutes | Minutes and songs this week |
| Playlist bests | Best total points per playlist, and roughly when |
| Athlete score | The 0–100 score. Off and locked for teens |

Details:

- **No times.** Friends never see a weekday or a clock time, only "today", "this week" or
  "earlier". The day changes at 05:00 UTC (midnight US Eastern), the same as the daily
  playlist; weeks start on Monday.
- **A best** is the total points of one full play of a playlist. The client must report a
  finished playlist with a second playlist event at the end (`completed: true`, the total
  points, and `partial: true` if the athlete skipped or rewound). A partial play does not
  count. The server supports this; the earlier game snapshot did not send that finished
  event. Bests and the news lines that use them depend on that integration, not merely on
  the server route existing.
- **Workout ids are opaque.** Friends get a short hash, not the server's event id, which
  starts with the exact time of the play.
- **Never shared:** movement data, calories, the hidden per-mode ratings, input type, email,
  real name, country, phone number and payment status.
- **Turning Friends off** hides the athlete from every friend at once but keeps the friend
  list.

### Weekly card: no ranks

The weekly card shows the group's total minutes first ("You and your friends moved 412 minutes
this week"). Then it lists you, then each friend who shares weekly minutes, **ordered by most
recent play, never by minutes**. There are no position numbers and no "you dropped a place".

### Feed and reactions

- The feed mixes your own and your friends' recent workouts, newest first, up to 50 items.
- Friends react with one of five emoji: 👍 💯 🙌 ❤️ 🔥. There is no free-text chat; the only
  text an athlete writes is their word-filtered handle.
- One reaction per friend per workout. It can be changed or removed. Only friends can react,
  and you can't react to your own workout.
- On a friend's workout you see emoji counts and your own reaction. On your own workouts you
  see who reacted.

### News lines

Up to 5 short lines for Home and Results. The server sends structured facts; the game words
them:

- the group's minutes this week;
- "Sam beat your best on Winter Nights" (this week);
- "You beat Sam's best";
- "Ana is on a 20-day streak" (7 days or more).

### Paid extra: trends

Paid athletes can read their own weekly minutes, songs and points for the last 26 weeks
(`GET /v1/me/trends`), for trend charts. Health-app sync is deferred: Apple Health and Health
Connect need a native phone app, and the Google Health API needs a paid yearly security
assessment.

## Notifications

**State: built on the server, sending switched off.** Social events can create queued messages;
that is not delivery. The settings `notify.email.enabled` and `notify.sms.enabled` default to
false and remain OFF. The scheduled dispatcher holds messages while their channel is disabled.
Email also needs a configured sender postal address. Provider readiness, deployment of new
source and permission to enable sending are separate from having a renderer or queue.

The client operations and payloads are in the
[notification contract](generated-chart-service-api.md#notifications); this page explains the
flow rather than duplicating the route table.

| Event | Email default (adult) | Email default (teen) | SMS |
| :--- | :--- | :--- | :--- |
| Friend request received | on | on | yes, if opted in |
| Request accepted | on | off, locked | no |
| Reactions daily digest | off | off, locked | no |
| Weekly digest | off | off, locked | no |
| Referral free month earned | on | off, locked | yes, if opted in |

**One alert, one channel.** When the athlete has SMS on, an alert that can go by SMS goes by
SMS **instead of** email, not both.

There is no web push. The server exposes a count of pending friend requests for a future
in-game dot. That response is not evidence that the published game displays a dot today.

### Email preparation and dispatch

1. A friend request, acceptance or earned referral can queue a social alert according to the
   recipient's channel preferences. Digest switches exist, but no digest producer is built.
2. When sending is enabled, dispatch rechecks the current age rules and preferences, rather
   than trusting the choices saved when the alert was queued. A disabled social email event
   is dropped; it cannot bypass a later teen correction or unsubscribe.
3. The renderer produces lightweight AeroBeat-branded HTML **and** a plain-text alternative.
   HTML has a labelled **Open AeroBeat** button, a labelled **Unsubscribe** link for social
   alerts, and a small grey mailing footer. Social alert bodies contain no other athlete's
   handle.
4. The unsubscribe link works without sign-in and turns off every social email event for
   that athlete. Legally required notices retain their complete notice text and omit the
   social unsubscribe link; they do not follow social-event opt-outs.
5. Email stays held without `notify.postalAddress`. The complete mailing address belongs only
   in live settings, not source, examples, screenshots or logs.
6. The email adapter receives both formats. A permanent `email_suppressed` result (a known
   bounce/complaint suppression) drops that queued row rather than retrying forever. Other
   provider failures retain the row for retry. The service README describes the AWS adapter's
   SES suppression check before each send.

These are implemented dispatch rules, **not evidence of a received email**. Sending remains OFF.

**SMS: adults only, explicit double opt-in.**

1. The athlete enters a US mobile number and ticks an unticked box. The wording is fixed and
   versioned: "Text me AeroBeat friend alerts. Up to 3 msgs/week. Msg & data rates may apply.
   Reply STOP to cancel, HELP for help. Consent is not required to use AeroBeat."
2. With SMS sending enabled and a provider connected, a 6-digit code goes to the phone. It
   lasts 15 minutes, allows 5 tries, and at most 5 codes can be requested a day. With sending
   OFF, the server reports that sending is pending; no code is delivered.
3. The opt-in counts only once the code is entered. This is the server's two-step contract,
   not a currently verified game screen or a working public SMS enrollment flow.

**Proof of consent.** On confirmation the service stores a consent record: the consent text
and version, the time, the IP address and the method. The consent record and the opt-out
record are both kept until 5 years after the opt-out, then expire. That covers the 4-year
window for claims under the US Telephone Consumer Protection Act (TCPA).

**Opting out.** Turning SMS off in Settings, or replying STOP (also STOPALL, UNSUBSCRIBE,
CANCEL, END or QUIT), opts the number out. HELP or INFO replies with the support contact.
Changing the number needs a new opt-in. The keyword handling exists in the service but is not
yet connected to an SMS provider.

**Content.** Texts are friend alerts only, never marketing. They never include another
athlete's handle, only "you have a new friend request", so a stranger can't put words into a
text.

**Quiet hours.** Texts go out only between 9 am and 8 pm in the athlete's time zone. Anything
outside that window waits until 9 am. The client must supply the browser's time zone when
starting SMS opt-in unless one is already saved; the server refuses opt-in without it. There
is no default zone for enrollment. The API allows the saved time zone to be changed.

**Caps.** At most 1 text a day and 3 in any 7 days per athlete. An alert over the cap is not
texted. It falls back to the email queue if that event's email switch is on; the email
channel must still pass its own delivery gates. Otherwise no external message is sent. The
pending-request count remains available to a client, not proof of an in-game alert.

## Referral reward

**State: built on the server.** It is two-sided: the invited friend gets a free month, and so
does the inviter.

**Who counts as referred.** A **new** account (created at most 7 days ago, never paid) that
sends a friend request by the inviter's invite link or friend code. The referral is recorded
once and never changes.

**The friend's reward.** Their first subscription checkout starts with a 30-day free trial.

**The inviter's reward.** A $5 credit (one month) on the inviter's Stripe customer balance.
Stripe takes it off the next invoice automatically, and credits don't expire.

- It is credited once the friend's **first paid invoice** is 30 days old and the subscription
  is still active, with no refund or dispute. Counting the trial, that is about 60 days after
  the friend subscribes.
- An inviter who isn't paying yet still gets the credit. It waits on a new Stripe customer
  until they subscribe ("You have a free month waiting").
- A nightly job checks every open referral against Stripe. Each credit uses a fixed key, so a
  retry never pays twice. The inviter gets a "free month earned" notification.

**Abuse rules:**

| Rule | Result |
| :--- | :--- |
| Same card as the inviter (Stripe card fingerprint) | void |
| Same email as the inviter, after lower-casing, removing `+tags` and Gmail dots | void |
| Inviter is a teen | no reward |
| Friend's refund or dispute before the credit | void |
| Refund or dispute within 60 days after the credit | the credit is reversed and the referral voided |
| Friend's subscription not active at 30 days | void |
| Either account deleted | void |
| 3 credits already this calendar month | waits for next month |
| 12 credits in the last year | capped, no reward |

An admin can void any referral with a reason. Every state change is logged on the referral.
The caps, amounts and day counts are server settings.

## Community totals

**State: built on the server.** `GET /v1/community` returns totals for the last 7 or 30 days:
athletes, plays, minutes, punches (Boxing) and hits (all judged hits, Flow and Boxing). It can
also total one playlist, one song or one country.

- **Signed-in plays only.** Guests send no activity, so they aren't counted. Guests can still
  read the totals.
- Totals are rebuilt at most once an hour.
- **Country** is sent by the game with each play (from the browser's language settings, no
  location prompt) and stored with that play. It is used only for country totals.
- **Country floor:** a country with fewer than 50 athletes in the window is reported as
  hidden.
- **Country opt-out:** the athlete preference `regionOptOut` prevents country being stored
  with their plays. The "Show my country" switch is reported in menu integration; this pass
  has not reverified it in the published game. See the
  [preferences contract](generated-chart-service-api.md#put-v1meprefs).
- Totals are anonymous sums. Deleting an account does not change past totals.

## Privacy and opt-outs

| What | How the athlete controls it |
| :--- | :--- |
| Friends as a whole | Friends on/off. Off hides you from every friend at once |
| Each shared category | Five share switches: workouts, streak, weekly minutes, bests, score |
| Being found by handle | Handle search on/off (always off for teens) |
| A specific person | Remove or block. Blocked athletes are not told |
| Email | A switch per event, plus one-click unsubscribe in every email |
| SMS | Off unless the athlete opts in; STOP or the Settings switch opts out |
| Country in community totals | "Show my country" (`regionOptOut`) |
| Movement data | The existing Capture Data opt-out (not shared with friends either way) |

**Deleting friends data.** The athlete can delete all their friends data themselves
(`DELETE /v1/friends/me`, also while Friends is off). This removes the profile's handle and
code, both sides of every friendship and request, their blocks, their summary, and reactions
given and received, and opts their phone number out of SMS. Only the age band and required
age metadata stay, with Friends off. Age corrections remain allowed after this deletion;
repeating the answer does not re-enable Friends or recreate the deleted handle/code. The
`aerobeat-web-api` client has the call, but this pass does not establish a shipped delete button.

An admin can do the same (`DELETE /v1/admin/athletes/:subject/social`); the admin version
removes the age band too. In both cases the SMS consent and opt-out records are kept as legal
proof until they expire. Deleting the whole account is still done by email, as the privacy
policy says.

**The privacy policy is live.** The policy at `aerobeat-website/legal/privacy/` (effective
2026-12-02) covers what this page describes:

- the age question, keeping only the age band, and under-13 accounts being deleted at once;
- the Friends profile, what friends can see, removing, blocking, and deleting Friends data
  in settings;
- the teen limits: no handle search, no score sharing, no SMS, email only for friend
  requests;
- invites and free months, including the same-card check through Stripe;
- email and SMS alerts, quiet hours, the text caps, and keeping consent records 5 years
  after opt-out;
- **SMS privacy:** “We do not share or sell mobile numbers or SMS opt-in data to third
  parties for marketing purposes.” This explicit clause is live in website revision
  `198e13a`.

It no longer says "we never show one person's activity to anyone else". It now says only
accepted friends see an athlete's activity. Policy wording about controls in settings is not
proof that each control is available in the published game; see the status table above.

## Integration limits and source differences

This update follows bsgen-service `d7a422a` (repeat age corrections and teen safety) and
`4456f95` (branded email and suppression handling), plus website `198e13a` (SMS privacy).
The age-correction plan records deployment and 15/15 live API checks at 13:35 ET on
2026-12-02, using vendor regression commit `954f6db`. That is backend evidence, not browser
acceptance. This pass does not establish deployment of the newer email renderer or actual
email/SMS delivery; sending stays OFF.

The [API contract](generated-chart-service-api.md#friends) remains the payload reference.
It reflects repeat age corrections, including after Friends deletion without re-enabling
Friends, as implemented in `d7a422a`.

Other integration limits retained from the previous snapshot:

- **Finished playlists:** the server accepts a completed, non-partial playlist event for
  playlist bests. The earlier game snapshot sent only the start event; completion integration
  was queued for 0.1.1. This pass has not reverified that game boundary, so it makes no new
  claim that playlist bests are populated.
- **Trends:** the server returns weekly minutes, songs and points, not an athlete-score trend.
- **Provider setup:** email needs the SES identity/DKIM setup, production access and the
  runtime postal-address setting. SMS needs number registration and provider/inbound wiring.
  Readiness must be checked separately before explicitly enabling either channel.
- **Game UI:** server profiles, notification preferences and alert counts do not establish
  a shipped Friends tab, age-correction screen, SMS enrollment screen or alert dot.

## Sources

Current change references:

- December 4 ghosts: service `fd4b38f`, `90a4452`, `87ddd2b`; `src/domain/ghosts.js`,
  `src/domain/ghost-format.js`, `src/api/handler.js` and README. Dated operator results:
  vendor `.plans/archive/2026-12-03-ghosts-deployment.md` and
  `.plans/archive/2026-12-03-ghosts-installed-status.md`.
- December 4 achievements: service `4690541`; `src/domain/achievements.js`,
  `src/domain/activity.js` and handler; vendor
  `.plans/2026-12-03-achievements-deployment.md` at frozen pair `4690541` / `1a81875`.

- `aerobeat-bsgen-service` README and `src/api/handler.js`, `src/domain/friends.js`,
  `src/domain/notify.js` at `d7a422a36dbfdd411ff4243ca5b23a0fd64288d5` (age corrections).
- `aerobeat-bsgen-service` README, `src/domain/notify.js` and `src/domain/notify-email.js`
  at `4456f956f6fe2d1e2fa77b3f0862da58d6031dc9` (email rendering and suppression).
- `aerobeat-bsgen-service/.plans/2026-12-02-age-corrections.md` (recorded backend live
  verification; frontend acceptance is separate).
- `aerobeat-website/legal/privacy/index.html` at
  `198e13adaba8e3f3f7ce898f29f7b9ca7db81b10` (SMS nonsharing clause).

Earlier feature references:

- aerobeat-web-assembly/.plans/2026-12-01-friends-design.md
- aerobeat-bsgen-service/src/api/handler.js
- aerobeat-bsgen-service/src/domain/friends.js
- aerobeat-bsgen-service/src/domain/friend-graph.js
- aerobeat-bsgen-service/src/domain/friend-activity.js
- aerobeat-bsgen-service/src/domain/notify.js
- aerobeat-bsgen-service/src/domain/referrals.js
- aerobeat-bsgen-service/src/domain/activity.js
- aerobeat-web-api/src/index.js
- aerobeat-vendor-aws/src/lambda.js
- aerobeat-vendor-aws/ops/deploy.sh
- aerobeat-vendor-aws/ops/e2e-friends.sh
- aerobeat-website/legal/privacy/index.html
