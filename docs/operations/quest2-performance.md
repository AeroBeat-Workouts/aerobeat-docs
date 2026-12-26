# Quest 2 performance

This page lists which parts of AeroBeat run below 90 frames per second (fps) on a real Meta Quest 2. Every number comes from a real headset run. Desktop and emulator numbers are not used here.

**Target:** 90 fps, which is 11.1 ms per frame. A frame over 50 ms is a visible hitch.

**Owner:** the t4ia3 performance lane. Update this page after every Quest 2 run and every performance change that goes live.

Last updated: December 26, 2026, 4:35 AM ET.

## Where AeroBeat runs below 90 fps

| Area | Measured on Quest 2 | Source and date | Fix in progress |
|---|---|---|---|
| VR menu idle, Frutiger Aqua | 74 fps | menuidle run, Dec 25 10:54 AM ET (Latest) | Sky drawn last: 83 fps on the same run. **Live in Latest** (assembly 81b4d76f, Dec 25 late evening); on-headset theme-switch/AR/gameplay checks still to run |
| VR menu idle, Frutiger Aero | 66 fps | same | Sky drawn last (live): 71 fps. Aero is still short of 90; it is the heaviest theme (162 draws per frame). Unused 8 MiB texture removed (live Dec 26, Latest 657a5df7); fps effect not yet measured on Quest |
| VR menu idle, Winter Holidays | 86 fps | same | Sky drawn last (live): 90 fps |
| VR menu idle, New Year's | 90 fps | same | Already at 90. Sky drawn last (live) cuts GPU time from 9.5 to 8.4 ms |
| Open Search | Worst frame 57 ms, 3 frames over 50 ms. Results start to appear 853 ms after selecting | menufps run, Dec 25 10:51 AM ET | Search speed work (target 0.4 s): about 210 ms on desktop emulation, not yet run on Quest |
| Open Library | Worst frame 63 ms, 51 frames over 22 ms, 67 fps while opening | same | Shared cover-texture cache for Search and Library, in prototype |
| Open Home | Worst frame 67 ms, 2 frames over 50 ms | same | Menu long-frame work, not shipped |
| Scroll Search or Library | Worst frame 30–66 ms, 0–3 frames over 50 ms | same | Same as above |
| Gameplay, Aqua, Flow, VR | 84–85 fps; 95% of frames under 14.3 ms; worst frame 52–83 ms | t4ia3 runs s9 and s10, Dec 24 about 8 AM and 4:10 PM ET | Gameplay script cuts. Gameplay is limited by the main thread, not the GPU |
| Gameplay on Aero, Winter Holidays and New Year's | **Never measured** | — | — |
| Gameplay in Boxing and Knees modes | **Never measured** | — | — |
| Song change between playlist songs (Up Next) | **Never measured** | — | Test driver ready. A fix (bead tn7go) waits on this run |
| AR passthrough, menu and gameplay | **Never measured** for fps. Only start-up checks ran (Dec 24) | — | — |
| Switching theme in VR | **Never measured** for fps | — | Check run queued |

## How these numbers are taken

- The headset kit lives on Cookie at `/mnt/dsh-scratch/t4ia3-quest/kit/`.
- `menuidle.mjs` records 12 s of VR Home and the headset's own fps and GPU time.
- `menufps.mjs` opens each menu screen in VR and records every frame for 7 s.
- `swapq.mjs` plays a three-song playlist and records each song change.
- Runs serve local builds to the headset, and all writes to the live API are blocked.
- When nobody can wake the controllers, a test-only calibration stub lets songs start. Numbers taken with it read slightly low, because no controllers are tracked or drawn. The table says so when it applies.

## Next run

These gaps can be filled in one run of about 45 minutes once the controllers are awake:

1. 60 s of gameplay on each theme in Flow, plus Boxing and Knees on one theme.
2. Song changes across a three-song playlist.
3. AR: menu idle and 60 s of Aqua gameplay.
4. Fps during and just after a VR theme switch.

Parts 2 and 4 can run now, without controllers.
