# Performance

AeroBeat's performance goal is stable timing on ordinary phones, laptops and standalone VR headsets. A late or dropped hit judgement ruins a workout. A slightly plainer scene does not.

Facts on this page are as of 2026-12-01.

## What runs during a song

Three loops run at different rates:

| Loop | Rate | Owner |
| :--- | :--- | :--- |
| Input | Webcam: at most 15 pose frames per second. VR: one controller or hand sample per display frame (72–120 Hz) | Webcam: `aerobeat-web-cv` with MediaPipe Pose Landmarker Lite on the CPU, in a Web Worker. VR: WebXR in `aerobeat-web-assembly` |
| Gameplay and rendering | The display's own refresh rate | `aerobeat-web-gameplay`, `aerobeat-web-renderer` (PlayCanvas) |
| Song clock | Continuous | `aerobeat-web-audio` (Web Audio) |

The song clock is the authority. Gameplay and rendering read it every frame. Input feeds the newest measured position; gameplay scores each sample at the song time it was measured. A slow tracking frame therefore delays a verdict but does not move it.

## Rules that keep timing stable

- **Heavy work happens before or after a song.** Downloading, unzipping, converting and hashing happen at import time, in a Web Worker. Nothing is converted during play.
- **One frame in flight.** The tracking worker holds at most one camera frame. A newer frame replaces an older one instead of queueing behind it.
- **One render per display frame.** Gameplay, cursors and effects are staged, then PlayCanvas draws once.
- **Fixed CPU tracking.** The production game uses one pinned MediaPipe model on the CPU. GPU tracking has been tried in private builds and is not the default.
- **Hidden tab, paused game.** When the page is hidden, gameplay, audio and tracking pause. Returning goes through a countdown.
- **Long recordings go to disk.** Movement recordings are written in small compressed chunks to browser storage instead of kept in memory.

## VR on Quest

VR gameplay is on `main` of `aerobeat-web-assembly` but **not in the live game** (0.0.158) as of 2026-12-01. It runs on review pages and has been playtested by Derrick on a Quest 2. See [VR and Webcam Input](vr-and-webcam-input.md).

A headset has a much tighter frame budget than a flat screen, and a missed frame is felt, not just seen. What the VR path does about it:

- **The XR session drives the frame loop.** One gameplay and render step runs per XR frame.
- **A cheaper scene in VR.** The renderer uses foveation (lower detail at the edge of the view), a 72 Hz target and no shadows.
- **A cheap judge.** In VR the judge sweeps about 1.4 s of hand history at 90 Hz, about 125 samples per hand. Its cost was brought from 137 ms to 3.4 ms per frame (95th percentile) on the benchmark.
- **A budget that fails the build.** `npm run perf:vr-judge` in `aerobeat-web-assembly` replays gameplay judging in Node and fails if the judge costs more than **8 ms per frame** at the 95th percentile.
- **A full-game probe.** `node scripts/perf-vr.mjs` runs the real `<aero-game>` on an emulated Quest 3 with the CPU throttled 4×. It reports XR frame time (50th, 95th and 99th percentile), spawn hitches and JavaScript memory.

Emulated headsets render only about 15 frames per second in a headless browser. Emulated numbers are for comparing builds, not for promising a real-headset frame rate. Real-headset proof is still Derrick's playtests.

## Targets

- **Phones are real targets.** Many playtests run on phones in a browser. Builds include phone performance probes (`npm run test:phone-performance` in `aerobeat-web-assembly`).
- **Quest is a real target.** The release human gate includes Derrick playing on Quest.
- **No fixed FPS number is promised** for flat play. Frame budgets are measured on real devices, not inherited from the Godot-era "90 FPS VR" target.

## Release performance gates

From release 0.1.0, performance is a release gate (approved 2026-12-01). The tooling is **built** (`scripts/release/perf-release.mjs` in `aerobeat-web-assembly`, on `main` since 2026-12-01). It measures:

- frame time on an emulated **Quest 2**;
- load time to a ready menu;
- JavaScript memory after a song.

Each is compared with the previous release; a regression of more than 20% fails. Release 0.1.0 set the first baseline on 2026-12-01 (`releases/perf-baseline.json`), with software rendering, so it is not a real Quest number. See [Release Process](../operations/release-process.md#release-tooling-status) and [Verification Standard](../operations/verification-standard.md#release-gate-tooling).

## What to measure

- Display frame interval: median, 95th percentile and missed frames.
- Tracking time per frame and the age of the newest pose (webcam).
- XR frame time and judge cost per frame (VR).
- Renderer CPU time.
- Hits and misses against a known recording, to catch regressions that frame times miss.

`aerobeat-web-assembly` has a private profiling recorder that keeps these numbers locally. They never appear in public snapshots or leave the device.

The earlier version of this page assumed a desktop PC build. Its points that still apply (prepare content before play, keep the song loop small) are folded in above.
