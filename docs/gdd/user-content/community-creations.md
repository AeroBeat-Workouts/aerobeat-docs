# Community Creations

AeroBeat's songs come from the community of Beat Saber mappers, from an AI chart generator, and from AeroBeat's own curated playlists. This page explains each source and says what is **live** (in game 0.0.158 on <https://www.aerobeat-workouts.com>), **built** (in code, not yet live) or **planned**. Facts are as of 2026-12-01.

## Terms

- **Chart:** the notes for one song at one difficulty in one mode (Flow or Boxing).
- **Song package:** what the game stores for one song: its charts plus the audio. It lives in the browser's own storage (IndexedDB) and can be exported as one `AEROPKG1` file.
- **Map:** a Beat Saber level made by a community mapper and shared on [BeatSaver](https://beatsaver.com).
- **bsgen:** an AI model that makes Beat Saber maps from audio, for songs nobody has mapped.

## Songs athletes bring (live)

- **BeatSaver import.** Search BeatSaver in the game and download a map.
- **Local ZIP import.** Open a Beat Saber map ZIP from your device.

Either way, the browser converts each difficulty into one Flow chart and two Boxing charts (with and without knee strikes). The result is saved as a song package in the athlete's own browser. Nothing is uploaded. All difficulties from one map share one copy of the audio.

Conversion rules: [BeatSaver to Flow](../../architecture/beatsaver-flow-v1-conversion.md) and [BeatSaver to Boxing](../../architecture/beatsaver-boxing-v1-conversion.md).

## Generated charts (live on the server)

For songs with no map, the chart service at `api.aerobeat-workouts.com` runs bsgen on a GPU worker, converts the result into Flow and Boxing charts, and stores the charts. It never keeps the audio; the browser adds its own copy.

- **Live:** the service and its API. See [Generated Chart Service API](../../architecture/generated-chart-service-api.md).
- **Built, not live:** the `menu-integration` branch downloads ready-made charts for playlist songs from the service.
- **Not in any game build yet:** asking for a new song to be generated from inside the game.

## Curated playlists

AeroBeat makes its own playlists. Agent curators plan them a month ahead, and scripts and server rules check them.

| What | Who gets it | State |
| :--- | :--- | :--- |
| **Daily playlist:** 3–4 songs, about 20 minutes, new every day | Everyone, including guests | Live on the server. In the game on `menu-integration` only. The first real daily, "December Kickoff", releases 00:00 ET on 2026-12-02. |
| **Archive** of past dailies | Paid athletes | Live on the server. Shown on `menu-integration` (locked for others). |
| **For You:** Recommended, Popular and New To You playlists | Paid athletes | Live on the server. Shown on `menu-integration`. |
| **Song library:** pick 12 new songs a day | Paid athletes | Live on the server. Not shown in any game build yet. |
| Athletes suggesting or voting on songs | — | Planned, later. |

Songs reached through a playlist are free to play. Details: [Playlists and curation](../../architecture/playlists-and-curation.md).

## Menu themes

A **theme** is a swappable 3D place for the menu: sky, ground, scenery and the look of the buttons. Each theme is its own repo.

- **Built, not live:** two themes (Frutiger Aqua and Frutiger Aero) in the menu integration build, the 0.1.0 release candidate (not released as of 2026-12-02). Winter Holidays and New Year's are built in their own repos but not in any game build yet. A playlist can carry a theme, and paid athletes can pick their own. Try them on the [review site](https://www.aerobeat-workouts.com/review/integration/).
- **Planned:** the **theme kit** (a manifest format, checks and reusable parts) aims for four new themes a week from January 2027. Themes are made by AeroBeat, not by athletes.

Details: [Menu themes and the theme kit](../../architecture/themes-and-theme-kit.md) and [Art direction](../art/overview.md).

## Community totals

The API reports weekly community totals (athletes, plays, minutes and punches) at `GET /v1/community`. This is live on the server, but no game build shows it yet.

## Not part of AeroBeat

- Hand-authored workout bundles with coaching or bundled scenery.
- Athlete-made gameplay skins or asset swaps.
- A mod.io catalog or paid per-workout downloads.

Avatars and cosmetics are planned ideas only; see [Locker Room](../meta/locker_room.md).
