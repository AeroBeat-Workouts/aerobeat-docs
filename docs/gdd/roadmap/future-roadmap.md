# Roadmap

!!! note "Status (2026-12-01)"
    This page lists what comes next. Most of it is planned or built but not yet live. Dates and order can change. For what is live today, see [AeroBeat status](../../architecture/status-2026-11.md).

## Where AeroBeat is today

- **Live:** game version 0.0.158 at <https://www.aerobeat-workouts.com>. Webcam play in Flow and Boxing, in any modern browser, including phones. BeatSaver and ZIP import, a local song library and Test mode.
- **Live on the server, not yet used by the live game:** daily playlists, generated charts, accounts, payment and the athlete score API.

## Next: release 0.1.0

0.1.0 is the first release under the new [release process](../../operations/release-process.md) (semantic versions, staging on the review site and a human gate). It is planned to ship the **menu integration build**: the 3D menu as the front door of the real game. That build is on the `menu-integration` branch and can be tried at [/review/integration/](https://www.aerobeat-workouts.com/review/integration/). Derrick must approve its contents, and most release tooling is still being built.

What the menu integration build adds, compared with 0.0.158:

- **Daily playlists in the game.** The free daily playlist loads from the server and plays its songs in order. See [Playlists and curation](../../architecture/playlists-and-curation.md).
- **3D menu themes,** with mouse, touch, webcam-wrist and VR menu input. See [Menu themes and the theme kit](../../architecture/themes-and-theme-kit.md).
- **Sign-in,** with the paid playlist archive and For You group shown to paid athletes and locked for others.

## Planned after that

These are approved plans. None is in the live game yet.

| Item | State (2026-12-01) | Read more |
| :--- | :--- | :--- |
| **VR play on Meta Quest** | Built and merged on `main`, not released. VR playlist advance (more than one song per VR session) is not done. | [VR and webcam input](../../architecture/vr-and-webcam-input.md) |
| **Athlete score** | Rating code and API built. Wiring it into the game is next: no difficulty select, a level indicator and an end-of-song card. | [Athlete score](../../architecture/athlete-score.md) |
| **Theme kit** | Three themes exist. The plan targets four new themes a week from January 2027. | [Menu themes and the theme kit](../../architecture/themes-and-theme-kit.md) |
| **Subscribe and billing in the game** | Payment is live on the server. The game has no Subscribe or Manage billing button yet. | [Account, Identity, and Entitlements](../../architecture/account-identity-and-entitlements.md) |
| **Paid song library in the game** | The server allows 12 new songs a day for paid athletes. The game does not show the library picks yet. | [Playlists and curation](../../architecture/playlists-and-curation.md) |
| **Generated charts at scale** | Generation runs on AeroBeat's own GPU machines first, with AWS as overflow. Bulk backfill of popular songs waits on a map-format audit. | [Generated Chart Service API](../../architecture/generated-chart-service-api.md) |

## Later ideas

These are design ideas with no approved plan and no code:

- Workout Points, streaks and weekly goals ([Gamification](../gamification/overview.md)).
- Leaderboards and personal-best comparison.
- Friends, challenge sharing and crews ([Crews](../social/crews.md)).
- Profile hub and Locker Room cosmetics ([Profile](../meta/profile.md), [Locker Room](../meta/locker_room.md)).
- Replays and ghost runs built on recorded motion ("Capture Data").
- Real-time multiplayer, only after solo play is proven.
- Store and arcade releases ([Stores & Arcades](../releases/digital-stores-and-arcades.md)).
- More gameplay modes beyond Flow and Boxing.
