# Technical Architecture Overview

AeroBeat is a browser game. It ships as one web component, `<aero-game>`, built from small JavaScript packages. A separate service on AWS generates charts and handles accounts.

For a one-page map of what is live today, see [AeroBeat status, November 2026](status-2026-11.md).

## At a glance

| | |
| :--- | :--- |
| **Runtime** | Any modern browser. No install, no desktop wrapper. |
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
| Renderer | `aerobeat-web-renderer` | Drawing notes, walls, sabers and gloves with PlayCanvas. |
| Content | `aerobeat-web-content` | Loading and verifying song packages; resolving which chart to play. |
| Content authoring | `aerobeat-web-content-authoring` | Converting Beat Saber maps to AeroBeat charts; the IndexedDB library; `AEROPKG1` export. |
| BeatSaver vendor | `aerobeat-web-vendor-beatsaver` | Searching BeatSaver, downloading maps, reading map ZIPs. |
| UI | `aerobeat-web-ui` | DOM web components: calibration, library, HUD, pause, countdown. |
| Style | `aerobeat-web-style` | CSS design tokens. |
| Contracts | `aerobeat-web-contracts` | Shared names and data shapes used across packages. |
| Hash | `aerobeat-web-hash` | SHA-1 and SHA-256 that work in any browser context. |

Packages talk only through public exports. Validation scripts in each repo fail the check if one package reaches into another's internals.

## How one run works

1. **Pick a song.** The athlete searches BeatSaver or opens a local ZIP. The browser converts every Standard difficulty into one Flow chart and two Boxing charts (with and without knee strikes). The result is saved to IndexedDB as a song package.
2. **Calibrate.** The camera starts. The athlete holds a T-pose for two seconds. `aerobeat-web-input` locks a 4×3 grid to the athlete's body.
3. **Count down and play.** The audio clock drives everything. Gameplay checks measured wrist, nose and knee positions against each note's collider. The renderer draws at the display's own frame rate.
4. **Finish.** Scores stay in the browser. The athlete can download the run's movement data and replay it in Test mode.

Camera video and pose data never leave the device.

## Modes

- **Flow:** the athlete slices notes with virtual sabers on a 4×3 grid. Arrow notes need the right swing direction. Bombs must be avoided. Walls must be dodged with the head.
- **Boxing:** the athlete throws straights, hooks and uppercuts, holds guards, squats and weaves. Knee strikes are optional.
- **Test:** an unranked mode that plays a song without the camera. It is used to check charts and tune visuals.

Conversion rules are in [BeatSaver to Flow](beatsaver-flow-v1-conversion.md) and [BeatSaver to Boxing](beatsaver-boxing-v1-conversion.md).

## The server

The browser does most of the work. The server exists for two things the browser cannot do alone:

1. **Generate charts** for songs that have no Beat Saber map. `aerobeat-bsgen-service` queues the job. A GPU worker runs bsgen, an AI map generator. The server converts the result to AeroBeat charts and stores them. Audio is never stored long-term.
2. **Know who the athlete is** and what tier they are on (free, paid or admin). The server uses that to apply daily limits and take payment.

The service never imports a vendor SDK. It talks to small interfaces ("seams"): storage, queue, sign-in, billing and athlete records. Vendor repos implement them: `aerobeat-vendor-aws`, `aerobeat-vendor-cognito`, `aerobeat-vendor-stripe` and `aerobeat-vendor-youtube`.

In the browser, `aerobeat-web-api` is the one place the game talks to the server. It handles sign-in, the current athlete, payment pages and API calls. It is built and tested, but the game does not use it yet.

Details:

- [Generated Chart Service API](generated-chart-service-api.md)
- [Backend API](backend_api.md)
- [Account, Identity, and Entitlements](account-identity-and-entitlements.md)
- [Browser API Manager](ugc-api-manager-topology.md)

## Design rules that carried over from Godot

- **Vendors sit behind AeroBeat interfaces.** Each outside provider gets its own vendor repo.
- **Small packages with one job each.** The Godot "lanes" (input, feature, content, asset, UI, tool) became the `aerobeat-web-*` packages above.
- **The song clock is the authority.** Timing comes from the audio clock, never from added-up frame times.

## What was dropped

- Godot, GDScript, GodotEnv addons and the Python MediaPipe sidecar.
- mod.io as a content catalog, and platform-store purchases of "premium workouts".
- The `song-package.yaml` folder format. Song packages are now validated JSON records, stored in IndexedDB and exported as `AEROPKG1` files.
- Dance and Step modes.
