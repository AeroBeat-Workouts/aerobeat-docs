# Quest 2 performance

This page lists which parts of AeroBeat run below 90 frames per second (fps) on a real Meta Quest 2. Every number comes from a real headset run. Desktop and emulator numbers are not used here.

**Target:** 90 fps, which is 11.1 ms per frame. A frame over 50 ms is a visible hitch.

**Owner:** the t4ia3 performance lane. Update this page after every Quest 2 run and every performance change that goes live.

Last updated: December 27, 2026, 8:30 AM ET.

## Where AeroBeat runs below 90 fps

| Area | Measured on Quest 2 | Source and date | Fix in progress |
|---|---|---|---|
| VR menu idle, Frutiger Aqua | 74 fps | menuidle run, Dec 25 10:54 AM ET (Latest) | Sky drawn last: 83 fps on the same run. **Live in Latest** (assembly 81b4d76f, Dec 25 late evening) |
| VR menu idle, Frutiger Aero | 66 fps | same | Sky drawn last (live): 71 fps. Aero is still short of 90; it is the heaviest theme (162 draws per frame). Unused 8 MiB texture removed (live Dec 26); fps effect not yet measured on Quest. Bead rqniy |
| VR menu idle, Winter Holidays | 86 fps | same | Sky drawn last (live): 90 fps |
| VR menu idle, New Year's | 90 fps | same | Already at 90. Sky drawn last (live) cuts GPU time from 9.5 to 8.4 ms |
| Open Search | Worst frame 57 ms, 3 frames over 50 ms. Results start to appear 853 ms after selecting | menufps run, Dec 25 10:51 AM ET | Repeat and back-to-default searches halved (about 0.92 to 0.42 s on Quest 2 emulation); approved for Latest Dec 26, not yet measured on the headset. New typed or tag searches still take about 0.9 to 1.0 s because of the server round trip. The Enter-frame cost (83 ms emulated) is bead 806ya |
| Open Library | Worst frame 63 ms, 51 frames over 22 ms, 67 fps while opening | same | Shared cover-texture cache live in Latest (Dec 26); not yet measured on the headset |
| Open Home | Worst frame 67 ms, 2 frames over 50 ms | same | Menu long-frame work, not shipped |
| Scroll Search or Library | Worst frame 30–66 ms, 0–3 frames over 50 ms | same | Same as above |
| Gameplay, Aqua, Flow, VR | Median 11.2 ms; 95% of frames under 16.4 ms; worst frame 161 ms; 71 of 3578 frames over 21 ms | kit run, Dec 26 about 7:45 PM ET (Latest, calibration stub) | Gameplay script cuts. Gameplay is limited by the main thread, not the GPU. Earlier runs: 84–85 fps (Dec 24) |
| Gameplay, Frutiger Aero, Flow, VR | **Median 14.9 ms (about 67 fps)**; 95% under 18.3 ms; worst frame 1350 ms; 72 of 2819 frames over 21 ms | same | Bead rqniy: trace the stalls and the per-frame cost |
| Gameplay, New Year's, Flow, VR | Median 11.3 ms; 95% under 16.6 ms; worst frame 263 ms; 86 of 3642 frames over 21 ms | same | — |
| Gameplay, Winter Holidays | **Never measured** | — | — |
| Gameplay in Boxing and Knees modes | **Never measured** | — | — |
| Song change between playlist songs (Up Next) | Latest (game a505ac4): worst frames 110 and 67 ms; 16–17 frames over 21 ms per change, 667–723 ms in total; song end to the "3" countdown 0.3–0.44 s. Was 326 and 348 ms on Dec 26 at 7:50 PM ET | kit run, Dec 27 about 7:40 AM ET (Guest, whole songs, 1 run) | Bead tn7go v3 (game 8d73e68, not live): chart setup `configureGameplayFromContent` drops from 25–66 ms to about 7 ms, but worst frames are 79 and 91 ms, now in next-song loading. "3" comes about 0.1–0.2 s later. Derrick: still "some hitching" |
| Radio, next song | Worst frames 140 ms (next song loading), 128 ms (into the countdown), 101 ms (song end) | kit run, Dec 26 about 8 PM ET | Radio lane (bead xydoa) |
| AR passthrough | Entering AR: worst frame 255 ms, 18 frames over 21 ms. Back to VR Home: worst 230 ms, 36 frames over 21 ms | kit run, Dec 26 about 7:40 PM ET | AR gameplay fps **never measured** |
| Switching theme in VR | To Aqua: worst 36 ms. To Aero: **worst 878 ms**, 35 frames over 21 ms. Back to Aqua: worst 190 ms | same | Bead rqniy for the Aero stall |

## How these numbers are taken

- The headset kit is a git repo on Pico at `~/.dsh/projects/aerobeat/quest2-kit/` (rebuilt Dec 26 after Cookie's drive failed). It runs on Chip, where the Quest 2 is plugged in.
- `skychecks.mjs` covers theme switches, an AR round trip and 60 s of gameplay per theme. `swapq.mjs` plays a three-song playlist and records each song change. `radioq.mjs` records Radio's next-song gaps.
- `menuidle.mjs` and `menufps.mjs` (the older Cookie kit) recorded VR Home idle fps and menu screen opens. They are not yet rebuilt.
- When nobody can wake the controllers, a test-only calibration stub lets songs start. Numbers taken with it read slightly low, because no controllers are tracked or drawn. All Dec 26 kit runs used it.
- Runs must use a Guest or test account, never an admin account.

## Next run

1. 60 s of gameplay on Winter Holidays, plus Boxing and Knees on one theme.
2. AR gameplay fps.
3. VR Home idle and screen opens on the rebuilt kit, after the Search change and cover cache.
4. Next-song loading frames (79–91 ms) for bead tn7go, with more than one run per build.
