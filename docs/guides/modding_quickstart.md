# Creator Quickstart

This page is for people who want to bring songs into AeroBeat or make a new look for its menu. Facts are as of 2026-12-01.

- **Live today (game 0.0.158):** import a Beat Saber map from BeatSaver, or from a local map ZIP.
- **Built, not live:** menu themes. They run on review pages and on the `menu-integration` branch, not in the live game.
- **Planned:** uploading or sharing your own songs with other athletes. There is no public upload or mod system.

## Terms

- **Beat Saber map:** a song chart made for the VR game Beat Saber. It is a ZIP with an `Info.dat` file, one file per difficulty and the song audio.
- **BeatSaver:** the public site that hosts Beat Saber maps (<https://beatsaver.com>).
- **Chart:** one playable difficulty of one song in one mode (Flow or Boxing).
- **Song package:** what AeroBeat stores for one song: its charts plus the audio, saved in your browser.

## Import a song

1. Open the game at <https://www.aerobeat-workouts.com> and open **Music**.
2. Either:
    - **Find BeatSaver maps:** search, pick a map and its version, then download it; or
    - **Choose local ZIP:** pick a Beat Saber map ZIP from your device.
3. Wait for the import to finish. The song appears under **Downloaded songs**.
4. Pick a difficulty and a mode, then **Start** (scored, with the camera) or **Test** (no camera, no score).

## What the game does with the map

Everything happens in your browser. The audio is not uploaded anywhere.

1. The game reads the map's **Standard** difficulties (Easy to Expert+). Other characteristics, such as 360° or one-saber maps, are skipped.
2. For each difficulty it writes **three charts**:
    - one **Flow** chart: notes to slice on a 4 × 3 grid, plus bombs, walls, arcs and chains;
    - two **Boxing** charts: one without knee strikes and one with them.
3. It checks every chart and saves one song package to your browser's storage (IndexedDB).

The conversion is fixed rules, not guesswork, so the same map always gives the same charts. Some Beat Saber objects do not carry over; for example, Boxing ignores bombs and arcs. The full rules are in [BeatSaver to Flow](../architecture/beatsaver-flow-v1-conversion.md) and [BeatSaver to Boxing](../architecture/beatsaver-boxing-v1-conversion.md).

A few Boxing settings in **Game Setup** (knee strike chance, spacing between moves, hand switching) are applied at import. After you change them, use **Reimport** on a song, or **Reimport All**, to rebuild its charts. A song imported from a local ZIP asks for the ZIP again. See the [Accessibility Guide](accessibility.md) for what those settings do.

Your library lives only in this browser. A song package can be exported as an `AEROPKG1` file.

## Songs without a Beat Saber map

AeroBeat's chart service can generate a map from audio with an AI map generator called **bsgen**, then convert it the same way. The service is live, but the live game has no button to request a generated song yet. See [Generated Chart Service API](../architecture/generated-chart-service-api.md) and [Playlists and curation](../architecture/playlists-and-curation.md).

## Make a menu theme

A **theme** is a swappable look for the new 3D menu: the sky, the ground, the glass buttons and small toys. Each theme is its own repo. Themes change looks only, never gameplay.

Themes are not in the live game yet. How to build one, the contracts it must meet and the checks it must pass are in [Themes and the theme kit](../architecture/themes-and-theme-kit.md#how-to-create-a-new-theme).

## Learn more

- [Choreography overview](choreography/overview.md): how charts are made.
- [User content overview](../gdd/user-content/overview.md): ideas for sharing content later (planned).
