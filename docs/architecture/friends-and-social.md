# Friends and Social

AeroBeat's social features are built for **encouragement, not ranking**. Friends see each
other's workouts, streaks, weekly minutes and playlist bests, and cheer each other with emoji.
There are no ranked boards, no position numbers and no global top-athletes list.

This page describes the feature as of **2026-12-01**. It covers friend requests, what friends
see, the feed and reactions, notifications, the referral reward, community totals, and privacy.

## Status at a glance

Each part is marked with one of three states:

- **Built (server):** live on the API (`aerobeat-bsgen-service`, deployed through
  `aerobeat-vendor-aws`) and checked by live end-to-end scripts. The game does not use it yet
  unless the row says so.
- **In game:** the game itself shows or uses it.
- **Planned:** designed, not built.

| Part | State |
| :--- | :--- |
| Age step, handle, friend code, share switches | Built (server) |
| Friend requests, invites, remove, block, reports, admin moderation | Built (server) |
| Summaries, weekly card, playlist bests, feed, reactions, news lines | Built (server) |
| Trend charts data (paid) | Built (server) |
| Notification settings, SMS opt-in with consent proof, quiet hours, caps, email unsubscribe | Built (server), **sending switched off** |
| Two-sided referral (friend's trial, inviter's credit, nightly job) | Built (server) |
| Community totals, 50-athlete country floor, country opt-out | Built (server) |
| "Show my country" switch in Settings → Privacy | In game (menu integration work) |
| Headset sign-in by device code (needed for friends in VR) | Built (server), in game (menu integration work) |
| Home friends card, Friends tab, VR code keypad and QR, Playlist detail and Results friend lines | Planned |
| Notifications settings screen, in-game alert dot | Planned |
| Email delivery (Amazon SES) and SMS delivery (toll-free number) | Planned: waiting for SES production access and number registration |
| STOP/HELP handling from the SMS provider | Planned: the server logic exists, but nothing calls it yet |
| Reactions and weekly email digests | Planned: the switches exist, nothing produces the digests |
| Privacy policy text for friends, age, SMS and referral | Planned (see [Privacy](#privacy-and-opt-outs)) |
| Health-app sync (Apple Health, Health Connect, Google Health API) | Planned, deferred |
| Community challenges | Future idea, not approved |

The design is `aerobeat-web-assembly/.plans/2026-12-01-friends-design.md`. The routes are in
[Generated Chart Service API](generated-chart-service-api.md#friends). Where the plan and
the code differ, this page describes the code and lists the differences at the end.

## Who can use friends

- **Signed-in athletes only.** Friends are free for every tier; they are a reason to create an
  account. Guests can still play and see community totals.
- **Age is asked once.** After the first sign-in the game asks for a birth **month and year**
  (`PUT /v1/me/age`). Only the **age band** is kept: `adult`, or `teen` (13–17) together with
  the month the athlete turns 18. The birth date itself is not stored.
- **Under 13: no account.** The service deletes the sign-in account and creates no social
  record. The athlete can keep playing as a guest.
- Until the age is answered, friends and notification routes answer `403 age_required`, and
  `GET /v1/me` returns `ageRequired: true`.
- **Teens get locked defaults.** "Locked" means the athlete can't turn the setting on until they
  turn 18:
    - handle search is off (friend codes and invite links still work);
    - athlete score sharing is off;
    - SMS is not offered;
    - they can invite friends but earn no referral reward.
- A teen becomes an adult automatically at the stored month. The locks lift, but the defaults
  don't loosen on their own: the athlete turns handle search and score sharing on themselves.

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
- **A best** is the total points of one full play of a playlist. A play marked as partial
  (skips or rewinds) does not count.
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

**State: built on the server, sending switched off.** Messages are queued and counted but
never sent. Two server settings (`notify.email.enabled`, `notify.sms.enabled`) stay off until
email has production access and the SMS number is registered. A nightly job runs delivery and
holds anything that can't go out yet.

| Event | Email default | SMS |
| :--- | :--- | :--- |
| Friend request received | on | yes, if opted in |
| Request accepted | on | no |
| Reactions daily digest | off | no |
| Weekly digest | off | no |
| Referral free month earned | on | yes, if opted in |

There is no web push. The in-game alert today is the count of pending friend requests
(`GET /v1/notify/alerts`), for a dot on the account chip.

**Email:**

- Every email has a one-click unsubscribe link (also usable as a List-Unsubscribe header). It
  works without signing in and turns off all email events for that athlete.
- Emails carry the company name. They contain no other athlete's handle.

**SMS: adults only, explicit double opt-in.**

1. The athlete enters a US mobile number and ticks an unticked box. The wording is fixed and
   versioned: "Text me AeroBeat friend alerts. Up to 3 msgs/week. Msg & data rates may apply.
   Reply STOP to cancel, HELP for help. Consent is not required to use AeroBeat."
2. A 6-digit code goes to the phone. It lasts 15 minutes, allows 5 tries, and at most 5 codes
   can be requested a day.
3. The opt-in counts only once the code is entered.

**Proof of consent.** On confirmation the service stores a consent record: the consent text
and version, the time, the IP address and the method. Opt-out records are kept for 5 years.
That covers the 4-year window for claims under the US Telephone Consumer Protection Act (TCPA).

**Opting out.** Turning SMS off in Settings, or replying STOP (also STOPALL, UNSUBSCRIBE,
CANCEL, END or QUIT), opts the number out. HELP or INFO replies with the support contact.
Changing the number needs a new opt-in. The keyword handling exists in the service but is not
yet connected to an SMS provider.

**Content.** Texts are friend alerts only, never marketing. They never include another
athlete's handle, only "you have a new friend request", so a stranger can't put words into a
text.

**Quiet hours.** Texts go out only between 9 am and 8 pm in the athlete's time zone. Anything
outside that window waits until 9 am. The time zone defaults to US Eastern and can be changed
in notification settings.

**Caps.** At most 1 text a day and 3 in any 7 days per athlete. A text over the cap is
dropped, not delayed.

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
- **Country opt-out:** `PUT /v1/me/prefs {"regionOptOut": true}`. The country is then never
  stored with that athlete's plays. The game has a "Show my country" switch for it.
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

**Account deletion.** An admin can remove an athlete's social data
(`DELETE /v1/admin/athletes/:subject/social`). This removes the profile, code and handle,
both sides of every friendship and request, their blocks, their summary, and reactions given
and received. SMS consent and opt-out records are kept as legal proof. There is no
self-service delete button yet; the privacy policy asks athletes to email for deletion.

**The privacy policy is behind the code.** The live policy at
`aerobeat-website/legal/privacy/` already covers country with plays, the 50-athlete floor and
the country opt-out. It still says "we never show one person's activity to anyone else", and
it has no section yet on friends, age bands, phone numbers and SMS consent, or referrals. The
design plan (section 11) has draft wording. It must ship before the game turns friends on.

## Where the plan and the code differ

As of 2026-12-01 (bsgen-service `cf146e3`):

1. **Reactions:** the plan lists four emoji; the code adds 🔥 (five).
2. **Referral is two-sided:** the plan gave only the inviter a free month. The code also gives
   the friend a 30-day trial, so the inviter's credit comes about 60 days after the friend
   subscribes, not 30.
3. **Monthly referral cap:** the plan says 3 a month; the code holds the 4th until next month
   instead of refusing it.
4. **Playlist bests need a finished `playlist_play`.** The code only records a best from a
   `playlist_play` with `completed: true` and points. The API contract tells the game to send
   `playlist_play` when a playlist **starts**. The `partial` flag the plan relies on is not
   accepted by the activity route yet (activity is still schema 2, not v3). Until the game
   sends a finished playlist event, bests and the news lines that use them stay empty.
5. **Teen email:** the plan says teens get email only for friend requests. The code gives teens
   the same email defaults as adults.
6. **Weekly window:** the plan says Monday–Sunday UTC; the code uses the 05:00 UTC day
   boundary.
7. **SMS over the cap:** the plan sends it by email or in game instead; the code drops it.
8. **Consent proof retention:** the plan keeps consent records 5 years after opt-out. The code
   keeps consent records with no expiry, and opt-out records for 5 years.
9. **Time zone:** the plan reads it from the browser; the code defaults to US Eastern until the
   game sends one.
10. **`age_required`:** the plan blocks every account route until age is answered; the code
    blocks only friends and notification routes.
11. **Handle at sign-up:** the plan makes the handle a required step right after age. The code
    creates the profile at the age step with no handle; the handle is set later.
12. **Routes:** `GET /v1/friends` returns the friend list only, and summaries are at
    `GET /v1/friends/view`. The feed has no `?before=` paging (50 items). Trends return
    minutes, songs and points, not athlete score. Community totals use
    `?window=&playlist=&song=&region=` and refresh hourly, not `?scope=` every 5 minutes.
13. **Account deletion** is admin-only so far; the plan describes it as part of deleting an
    account.

## Sources

- aerobeat-web-assembly/.plans/2026-12-01-friends-design.md
- aerobeat-bsgen-service/src/api/handler.js
- aerobeat-bsgen-service/src/domain/friends.js
- aerobeat-bsgen-service/src/domain/friend-graph.js
- aerobeat-bsgen-service/src/domain/friend-activity.js
- aerobeat-bsgen-service/src/domain/notify.js
- aerobeat-bsgen-service/src/domain/referrals.js
- aerobeat-bsgen-service/src/domain/activity.js
- aerobeat-vendor-aws/src/lambda.js
- aerobeat-vendor-aws/ops/deploy.sh
- aerobeat-vendor-aws/ops/e2e-friends.sh
- aerobeat-website/legal/privacy/index.html
