# Project Glossary

Terms used across the AeroBeat docs, as of 2026-12-01. "Live" means in the released game (0.0.158) or the deployed API. "Built" means the code exists but athletes cannot use it yet. "Planned" means not built.

## Playing

| Term | Definition |
| :--- | :--- |
| **Athlete** | A person playing AeroBeat. |
| **`<aero-game>`** | The web component that is the whole game. Built by `aerobeat-web-assembly`. |
| **Flow** | The saber mode: slice notes on a 4×3 grid, swing arrows the right way, avoid bombs, dodge walls. |
| **Boxing** | The strike mode: straights, hooks, uppercuts, guards, squats, weaves, and optional knee strikes. |
| **Test mode** | An unranked mode that plays a song without the camera, for checking charts and visuals. |
| **Calibration** | The two-second T-pose at the start of a webcam run that fits the 4×3 grid to the athlete's body. In VR, a one-second controller T-pose does the same job. |
| **Webcam play** | Playing in front of a camera. The browser tracks the body on the device. Live. |
| **VR play** | Playing in a headset browser (Quest) with controllers or tracked hands, no camera. Built on `main`, not released. See [VR and webcam input](../../architecture/vr-and-webcam-input.md). |
| **Athlete score** | A 0–100 skill number shown to the athlete. It blends four hidden ratings (Flow and Boxing, webcam and VR). The game will use the rating to pick and switch chart difficulty, so there is no difficulty menu. API live; game wiring planned. See [Athlete score](../../architecture/athlete-score.md). |

## Songs and charts

| Term | Definition |
| :--- | :--- |
| **Song package** | One song as AeroBeat stores it: metadata, charts for every difficulty and mode, and the audio. Validated JSON in the browser's IndexedDB. |
| **`AEROPKG1`** | The single-file export format for a song package. |
| **Chart** | One playable difficulty of one song in one mode. |
| **Set** | The record inside a song package that pairs one song with one chart. |
| **Collection** | All difficulties imported from one BeatSaver map version, stored together with shared audio. |
| **BeatSaver** | The public site of community Beat Saber maps. AeroBeat imports from it. |
| **bsgen** | An AI model that generates Beat Saber maps from audio. Used by the chart service. |
| **Chart service** | `aerobeat-bsgen-service` at `api.aerobeat-workouts.com`. Generates and caches charts, and serves playlists, accounts and ratings. |

## Playlists

| Term | Definition |
| :--- | :--- |
| **Playlist** | An ordered group of songs made by AeroBeat. Playlists are curated by agents, checked by scripts and server rules, and served by the API. Live on the API; the game reads them only on the `menu-integration` branch. See [Playlists and curation](../../architecture/playlists-and-curation.md). |
| **Daily playlist ("the daily")** | Today's playlist: 3–4 songs, about 20 minutes, free for everyone including guests. The day changes at midnight US Eastern. |
| **Archive** | Every past daily playlist. Paid athletes can play all of it. |
| **For You** | A personal group of three archive playlists for paid athletes: Recommended, Popular and New To You. API live; shown only on the `menu-integration` branch, not in the live game. |
| **Library / pick** | A paid athlete's own song list. A pick adds a song to it; paid athletes can pick 12 new songs a day. |

## Menu and themes

| Term | Definition |
| :--- | :--- |
| **3D menu** | The new menu: a 3D place the athlete stands in, used with mouse, touch, webcam wrists or VR controllers. Built; in the real game only on the `menu-integration` branch. |
| **Theme** | A swappable look for the 3D menu: sky, ground, button glass and small toys. Each theme is its own repo (`aerobeat-theme-<id>`). Three exist: Frutiger Aero, Frutiger Aqua and Winter Holidays. See [Themes and theme kit](../../architecture/themes-and-theme-kit.md). |
| **Theme kit** | The shared schema (`theme.json`), tools and parts for making themes quickly. Plan approved 2026-12-01; target four new themes a week from January. |
| **Verb** | A small toy in a theme's scenery, outside the menu buttons, such as popping a bubble (`pop`), drawing in snow (`draw`) or launching something into the sky (`launch`). The menu runtime owns the input; the theme draws the result. |

## Accounts

| Term | Definition |
| :--- | :--- |
| **Tier** | What an athlete may do: `free`, `paid` or `admin`. A signed-out visitor is a **guest**. |
| **AeroBeat Premium** | The paid tier, $5/month through Stripe. |

## Code and process

| Term | Definition |
| :--- | :--- |
| **Vendor repo** | A repo that wraps one outside provider behind an AeroBeat interface. |
| **Seam** | An AeroBeat-defined interface that a vendor repo implements. |
| **Coordinator** | The agent session that assigns work to Task Leads and owns the human gate with Derrick. See [How to start work](../../operations/start-work.md). |
| **Task Lead ("Lead")** | An agent session that owns one bounded assignment (for example VR gameplay or the theme kit), does the work with worker subagents, proves it, and reports to the Coordinator. |
| **Golden** | A stored reference screenshot that tests compare against, with a 5% tolerance. See [Verification standard](../../operations/verification-standard.md). |

## Retired and planned terms

| Term | Definition |
| :--- | :--- |
| **Track View / Portal View** | Godot-era presentation names. The web game does not use them. |
| **Workout package** | Godot-era name for a downloadable workout. Not adopted; the web game uses song packages and playlists. |
| **Avatar, Cosmetic, Workout Points** | Progression ideas. Planned, not built. |
