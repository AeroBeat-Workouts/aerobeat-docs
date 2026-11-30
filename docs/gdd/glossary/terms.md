# Project Glossary

Terms used across the AeroBeat docs, as of November 2026.

| Term | Definition |
| :--- | :--- |
| **Athlete** | A person playing AeroBeat. |
| **`<aero-game>`** | The web component that is the whole game. Built by `aerobeat-web-assembly`. |
| **Flow** | The saber mode: slice notes on a 4×3 grid, swing arrows the right way, avoid bombs, dodge walls. |
| **Boxing** | The strike mode: straights, hooks, uppercuts, guards, squats, weaves, and optional knee strikes. |
| **Test mode** | An unranked mode that plays a song without the camera, for checking charts and visuals. |
| **Calibration** | The two-second T-pose at the start of a run that fits the 4×3 grid to the athlete's body. |
| **Song package** | One song as AeroBeat stores it: metadata, charts for every difficulty and mode, and the audio. Validated JSON in the browser's IndexedDB. |
| **`AEROPKG1`** | The single-file export format for a song package. |
| **Chart** | One playable difficulty of one song in one mode. |
| **Set** | The record inside a song package that pairs one song with one chart. |
| **Collection** | All difficulties imported from one BeatSaver map version, stored together with shared audio. |
| **Playlist** | A planned grouping of several songs. Not built. |
| **BeatSaver** | The public site of community Beat Saber maps. AeroBeat imports from it. |
| **bsgen** | An AI model that generates Beat Saber maps from audio. Used by the chart service. |
| **Chart service** | `aerobeat-bsgen-service` at `api.aerobeat-workouts.com`. Generates and caches charts. |
| **Tier** | What an athlete may do: `free`, `paid` or `admin`. A signed-out visitor is a **guest**. |
| **AeroBeat Premium** | The paid tier, $5/month through Stripe. |
| **Vendor repo** | A repo that wraps one outside provider behind an AeroBeat interface. |
| **Seam** | An AeroBeat-defined interface that a vendor repo implements. |
| **Track View / Portal View** | Presentation terms from the Godot era. The web game does not use these names; Boxing offers a lanes view and a grid view. |
| **Avatar, Cosmetic, Workout Points** | Planned progression ideas. Not built. |
