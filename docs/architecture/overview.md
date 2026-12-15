# Technical Architecture Overview

AeroBeat is a browser game. It ships as one web component, `<aero-game>`, built from small JavaScript packages. A separate service on AWS generates charts, serves daily playlists and handles accounts.

Stable is **0.1.2**; 0.1.3 was skipped, and the newer Latest and release-candidate builds are separate review artifacts. This page maps package responsibilities, not the current release tuple. See [AeroBeat status](status-2026-11.md) and [release state](../operations/release-process.md#current-release-state) for dated delivery and acceptance.

## At a glance

| | |
| :--- | :--- |
| **Runtime** | Any modern browser. No install, no desktop wrapper. VR headsets use the browser's WebXR support; acceptance depends on the tested release/build. |
| **Language** | JavaScript (ES modules) with JSDoc types. |
| **Build** | Vite. Packages link to each other as local `file:` dependencies. |
| **3D rendering** | PlayCanvas. |
| **Body tracking** | MediaPipe Pose Landmarker Lite, running on the CPU (WebAssembly) in a Web Worker. |
| **Audio** | Web Audio. The audio clock is the game clock. |
| **Storage** | IndexedDB in the browser for the song library, settings and scores. |
| **Server** | `aerobeat-bsgen-service` on AWS Lambda, with DynamoDB and S3. |

The earlier Godot prototype (Godot 4, GDScript, a Python camera sidecar) is no longer developed. Its documents are in the [Godot-era archive](../archive/godot-era/README.md).

## The game: `<aero-game>`

`aerobeat-web-assembly` builds the game. It defines the `<aero-game>` element. The element fills its parent box. It can run on a page directly or inside a cross-origin iframe.

Each time the element connects to a page, it builds a fresh set of services. When it disconnects, it tears all of them down. Two games on one page do not share state. One page-wide coordinator decides which game may use the camera and audio at a time.

The services, and the package that owns each one:

| Service | Package | Owns |
| :--- | :--- | :--- |
| Video | `aerobeat-web-video` | Camera permission, camera streams, video surfaces. |
| Camera/CV | `aerobeat-web-cv` | Turning camera frames into normalized pose frames. |
| Pose vendor | `aerobeat-web-vendor-mediapipe` | Loading and running MediaPipe. Nothing else sees MediaPipe types. |
| Input | `aerobeat-web-input` | T-pose calibration and mapping body points onto the athlete's play grid. |
| Audio | `aerobeat-web-audio` | Playing the song and providing the authoritative song clock. |
| Gameplay | `aerobeat-web-gameplay` | Judging hits and misses, scoring, pauses and countdowns. |
| Renderer | `aerobeat-web-renderer` | Drawing notes, walls, sabers, gloves and the VR view with PlayCanvas. |
| Content | `aerobeat-web-content` | Loading and verifying song packages; resolving which chart to play. |
| Content authoring | `aerobeat-web-content-authoring` | Converting Beat Saber maps to AeroBeat charts; the IndexedDB library; `AEROPKG1` export. |
| BeatSaver vendor | `aerobeat-web-vendor-beatsaver` | Searching BeatSaver, downloading maps, reading map ZIPs. |
| UI | `aerobeat-web-ui` | DOM web components: calibration, library, HUD, pause, countdown. |
| Style | `aerobeat-web-style` | CSS design tokens. |
| Contracts | `aerobeat-web-contracts` | Shared names and data shapes used across packages. |
| Hash | `aerobeat-web-hash` | SHA-1 and SHA-256 that work in any browser context. |

Packages talk only through public exports. Validation scripts in each repo fail the check if one package reaches into another's internals.

## How one run works

1. **Pick a workout.** The menu selects a daily, library workout or song and resolves its actual packages. Map and variant processing follows the [server-only processing policy](generated-chart-service-api.md#december-12-decisions-processing-cache-and-catalog), not the historical browser-conversion flow.
2. **Calibrate.** Webcam or VR supplies genuine measured geometry. The current browser-local retention and explicit remeasurement policy is described in [input](vr-and-webcam-input.md#calibration-approved-browser-local-policy-integration-in-progress); source and installed checks remain distinct.
3. **Count down and play.** The audio clock drives everything. Gameplay checks measured poses against each note's collider. The renderer draws at the display's own frame rate.
4. **Finish.** The run reaches Results. Saving local scores and recording account activity are separate responsibilities; see the current account and playlist contracts. Starting a song or skipping one is not a completed workout.

Camera video and pose data never leave the device.

In VR the same judge is used. The headset supplies the two hand poses directly, so there is no camera and no pose model. The VR input code lives in `aerobeat-web-assembly` and `aerobeat-web-renderer`. See [VR and webcam input](vr-and-webcam-input.md).

## Modes

- **Flow:** the athlete slices notes with virtual sabers on a 4×3 grid. Arrow notes need the right swing direction. Bombs must be avoided. Walls must be dodged with the head.
- **Boxing:** the athlete throws straights, hooks and uppercuts, holds guards, squats and weaves. Knee strikes are optional.
- **Test:** an unranked mode that plays a song without the camera. It is used to check charts and tune visuals.

Conversion rules are in [BeatSaver to Flow](beatsaver-flow-v1-conversion.md) and [BeatSaver to Boxing](beatsaver-boxing-v1-conversion.md).

## The server

The browser owns input, rendering and playback. The server owns processing and shared records:

1. **Generate charts** for songs that have no Beat Saber map. `aerobeat-bsgen-service` queues the job. A GPU worker runs bsgen, an AI map generator (source: `gambit-bsgen`). Workers run first on AeroBeat's home GPU machines, with AWS GPUs as overflow. The server converts the result to AeroBeat charts and stores them. Audio is never stored long-term.
2. **Know who the athlete is** and what tier they are on (guest, free, paid or admin). The server uses that to decide playlist access and the daily song allowance, and to take payment.
3. **Serve playlists and record play.** The daily playlist, the archive, the athlete's library, play activity and the athlete rating live on the server. See [Playlists and curation](playlists-and-curation.md) and [Athlete score](athlete-score.md).

The service never imports a vendor SDK. It talks to small interfaces ("seams"): storage, queue, sign-in, billing and athlete records. Vendor repos implement them: `aerobeat-vendor-aws`, `aerobeat-vendor-cognito`, `aerobeat-vendor-stripe` and `aerobeat-vendor-youtube`.

In the browser, `aerobeat-web-api` is the one place the game talks to the server. It handles sign-in, the current athlete, payment pages and API calls. The current menu uses it for service-backed data; individual host features still require their dated installed checks.

Details:

- [Generated Chart Service API](generated-chart-service-api.md)
- [Backend API](backend_api.md)
- [Account, Identity, and Entitlements](account-identity-and-entitlements.md)
- [Browser API Manager](ugc-api-manager-topology.md)
- [Playlists and curation](playlists-and-curation.md)
- [Athlete score](athlete-score.md)

## Current delivery boundaries

The old December 2 “built, not yet live” inventory is superseded. Stable 0.1.2 already includes the shared menu and flat/VR paths. Later menu, discovery, calibration and gameplay work must be attributed to its actual Latest or candidate build, not backdated into stable.

- [Menu UI](menu-design.md) records shared-screen intake and remaining host checks.
- [Themes and theme kit](themes-and-theme-kit.md) separates public themes from private candidates and physical acceptance.
- [VR and webcam input](vr-and-webcam-input.md) records calibration, browsing-only Mouse and unresolved input checks.
- [Athlete score](athlete-score.md) describes rating policy and its delivery boundaries.
- [Playlists and curation](playlists-and-curation.md) records public discovery and the full-playthrough daily validation requirement. Music discovery is not a paid-only library.
- [Account, Identity, and Entitlements](account-identity-and-entitlements.md) separates guest access, account features and paid modes.

### December 15 audio-clock source correction

Native music time remains authoritative through buffering and seeking. Audio source `d6f8b79` settles a confirmed native end before exposing a stopped clock; `6b1c170` clamps the native position to decoded music duration until the actual end transfers timing to any silent scoring tail. This prevents a last-packet duration disagreement from advancing the scoring tail early. These are source corrections, not proof that every song reaches Results on Latest or a release candidate. See the [audio service source and regression tests](https://github.com/AeroBeat-Workouts/aerobeat-web-audio/commit/6b1c170c327021ba038d17648045b5a53136b597).

How work is proven and shipped: [Verification standard](../operations/verification-standard.md) and [Release process](../operations/release-process.md).

## Design rules that carried over from Godot

- **Vendors sit behind AeroBeat interfaces.** Each outside provider gets its own vendor repo.
- **Small packages with one job each.** The Godot "lanes" (input, feature, content, asset, UI, tool) became the `aerobeat-web-*` packages above.
- **The song clock is the authority.** Timing comes from the audio clock, never from added-up frame times.

## What was dropped

- Godot, GDScript, GodotEnv addons and the Python MediaPipe sidecar.
- mod.io as a content catalog, and platform-store purchases of "premium workouts".
- The `song-package.yaml` folder format. Song packages are now validated JSON records, stored in IndexedDB and exported as `AEROPKG1` files.
- Dance and Step modes.
