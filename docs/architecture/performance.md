# Performance

AeroBeat's performance goal is stable timing on ordinary phones and laptops. A late or dropped hit judgement ruins a workout. A slightly plainer scene does not.

## What runs during a song

Three loops run at different rates:

| Loop | Rate | Owner |
| :--- | :--- | :--- |
| Pose tracking | At most 15 frames per second | `aerobeat-web-cv` with MediaPipe Pose Landmarker Lite on the CPU, in a Web Worker |
| Gameplay and rendering | The display's own refresh rate | `aerobeat-web-gameplay`, `aerobeat-web-renderer` (PlayCanvas) |
| Song clock | Continuous | `aerobeat-web-audio` (Web Audio) |

The song clock is the authority. Gameplay and rendering read it every frame. Pose tracking feeds the newest measured position; gameplay scores each sample at the song time it was measured. A slow tracking frame therefore delays a verdict but does not move it.

## Rules that keep timing stable

- **Heavy work happens before or after a song.** Downloading, unzipping, converting and hashing happen at import time, in a Web Worker. Nothing is converted during play.
- **One frame in flight.** The tracking worker holds at most one camera frame. A newer frame replaces an older one instead of queueing behind it.
- **One render per display frame.** Gameplay, cursors and effects are staged, then PlayCanvas draws once.
- **Fixed CPU tracking.** The production game uses one pinned MediaPipe model on the CPU. GPU tracking has been tried in private builds and is not the default.
- **Hidden tab, paused game.** When the page is hidden, gameplay, audio and tracking pause. Returning goes through a countdown.
- **Long recordings go to disk.** Movement recordings are written in small compressed chunks to browser storage instead of kept in memory.

## Targets

- **Phones are real targets.** Many playtests run on phones in a browser. Builds include phone performance probes (`npm run test:phone-performance` in `aerobeat-web-assembly`).
- **No fixed FPS number is promised.** Frame budgets are measured on real devices, not inherited from the Godot-era "90 FPS VR" target.
- **VR is optional.** The new 3D menu can enter WebXR, but gameplay is designed for a flat screen and camera.

## What to measure

- Display frame interval: median, 95th percentile and missed frames.
- Tracking time per frame and the age of the newest pose.
- Renderer CPU time.
- Hits and misses against a known recording, to catch regressions that frame times miss.

`aerobeat-web-assembly` has a private profiling recorder that keeps these numbers locally. They never appear in public snapshots or leave the device.

The earlier version of this page assumed a desktop PC build. Its points that still apply (prepare content before play, keep the song loop small) are folded in above.
