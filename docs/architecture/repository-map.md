# Repository Map

Use this map to find the repo that owns a piece of work. All repos live in the [AeroBeat-Workouts](https://github.com/AeroBeat-Workouts) GitHub organisation.

The map has three parts: active web repos, active server repos, and the Godot-era repos that are no longer developed.

## The game (browser)

| Repo | Owns |
| :--- | :--- |
| `aerobeat-web-assembly` | The `<aero-game>` web component and deployable game builds. Wires every package below into one game. Also holds the new 3D menu runtime (`src/menu`, not yet in the live game). |
| `aerobeat-web-contracts` | Shared service IDs, event names, element names, coordinate spaces and data shapes. |
| `aerobeat-web-video` | Camera permission, camera and video streams, video surfaces. |
| `aerobeat-web-cv` | Camera frames to normalized pose frames, through a vendor-neutral pose adapter. |
| `aerobeat-web-input` | T-pose calibration, the athlete's 4×3 grid, and measured Flow/Boxing input evidence. |
| `aerobeat-web-audio` | Song playback, volume buses and the authoritative song clock. |
| `aerobeat-web-gameplay` | Hit and miss judgement, scoring, pauses, countdowns. |
| `aerobeat-web-renderer` | PlayCanvas rendering of notes, walls, equipment and feedback. |
| `aerobeat-web-content` | Loading and verifying song packages; choosing the chart to play. |
| `aerobeat-web-content-authoring` | Beat Saber map to Flow/Boxing conversion, the IndexedDB library, `AEROPKG1` export, and assembly of server-generated charts. |
| `aerobeat-web-ui` | DOM web components: calibration, library, import progress, HUD, pause, countdown. |
| `aerobeat-web-style` | CSS design tokens and base styles. |
| `aerobeat-web-hash` | SHA-1 and SHA-256 for windows and workers, with or without WebCrypto. |
| `aerobeat-web-vendor-beatsaver` | BeatSaver search, download and map ZIP inspection. |
| `aerobeat-web-vendor-mediapipe` | MediaPipe Pose Landmarker loading and output normalization. |
| `aerobeat-web-vendor-cognito` | Browser sign-in with Amazon Cognito (hosted page, PKCE, token refresh, sign-out). |
| `aerobeat-web-api` | The game's single manager for athlete identity, entitlements and calls to the AeroBeat API. Not yet used by the game. |

## The server and its vendors

| Repo | Owns |
| :--- | :--- |
| `aerobeat-bsgen-service` | The API at `api.aerobeat-workouts.com`: chart cache, generation queue, workers, admission and tiers, uploads, takedowns, accounts. Names no vendors; uses seams. |
| `aerobeat-vendor-aws` | S3 and DynamoDB stores (including `aerobeat-athletes`), the Lambda entry point that composes all vendors, and the deploy script. |
| `aerobeat-vendor-cognito` | Server-side check of Cognito sign-in tokens. |
| `aerobeat-vendor-stripe` | Stripe checkout, billing portal and webhook verification. |
| `aerobeat-vendor-youtube` | Server-side YouTube audio download with yt-dlp, plus the home-network audio mirror. |
| `aerobeat-e2e-testing` | End-to-end tests: real maps through real AeroBeat intake and conversion; the service on real or emulated AWS stores. |

## Site, art and docs

| Repo | Owns |
| :--- | :--- |
| `aerobeat-website` | Publishes the game, `/legal/` pages and `/review/` to www.aerobeat-workouts.com (S3 + CloudFront). |
| `aerobeat-asset-gameplay` | Engine-neutral gameplay art: Blender sources and released GLBs. |
| `aerobeat-branding` | Logos, icons and gameplay icon masters. |
| `aerobeat-theme-frutiger-aero`, `aerobeat-theme-helvetica-aqua` | Menu themes for the new 3D menu. |
| `aerobeat-docs` | This documentation site. |

## Godot-era repos: where the ideas went

These repos belong to the earlier Godot prototype. They are no longer developed, and the plan is to archive them on GitHub. Where a concept carried over, the web successor is listed.

| Godot repo(s) | Web successor | Notes |
| :--- | :--- | :--- |
| `aerobeat-assembly-community` | `aerobeat-web-assembly` | The PC desktop app became a browser web component. |
| `aerobeat-input-core`, `aerobeat-input-camera-tracking` | `aerobeat-web-input`, `aerobeat-web-contracts` | |
| `aerobeat-input-mediapipe-python`, `aerobeat-vendor-mediapipe-python`, `aerobeat-input-mediapipe-native` | `aerobeat-web-vendor-mediapipe`, `aerobeat-web-cv` | The Python sidecar was dropped. MediaPipe now runs in the browser. |
| `aerobeat-input-keyboard`, `-mouse`, `-touch`, `-gamepad`, `-joycon-hid`, `-xr` | none | Dropped. Gameplay input is camera only. The new menu accepts mouse, touch and VR controllers for navigation. |
| `aerobeat-mode-core`, `aerobeat-mode-boxing`, `aerobeat-mode-flow`, `aerobeat-gameplay-runner` (earlier `aerobeat-feature-*`) | `aerobeat-web-gameplay` | |
| `aerobeat-content-core`, `aerobeat-tool-content-authoring` | `aerobeat-web-content`, `aerobeat-web-content-authoring` | The `song-package.yaml` format was dropped. |
| `aerobeat-vendor-beatsaver` | `aerobeat-web-vendor-beatsaver` | |
| `aerobeat-tool-api`, `aerobeat-vendor-modio` | `aerobeat-web-api` | mod.io was dropped. The AeroBeat API is AeroBeat's own service. |
| `aerobeat-tool-audio-player`, `aerobeat-vendor-godot-audio` | `aerobeat-web-audio` | |
| `aerobeat-tool-video-player`, `aerobeat-vendor-godot-video`, `aerobeat-tool-camera-*` | `aerobeat-web-video`, `aerobeat-web-cv` | |
| `aerobeat-ui-core`, `aerobeat-ui-kit-community`, `aerobeat-ui-shell-*` | `aerobeat-web-ui`, `aerobeat-web-style` | |
| `aerobeat-spatial-ui-*` | `aerobeat-web-assembly/src/menu` | The world-space menu took this role. |
| `aerobeat-environment-*`, `aerobeat-tool-gaussian-splat-loader`, `aerobeat-vendor-gdgs` | `aerobeat-web-assembly` environments and menu themes | |
| `aerobeat-asset-core`, `aerobeat-asset-prototypes` | `aerobeat-asset-gameplay` | |
| `aerobeat-tool-core`, `aerobeat-tool-settings`, `aerobeat-tool-headless-manager`, `aerobeat-tool-device-detection`, `aerobeat-tool-gltf-loader`, `aerobeat-tool-image-loader`, `aerobeat-vendor-godot-*` | none | Godot-specific. Browser APIs cover these needs. |
| `aerobeat-template-*` | none | GitHub templates for Godot repos. No web templates exist yet. |

The Godot repo map, as it was, is in the archive: [Repository Map (Godot era)](../archive/godot-era/architecture/repository-map.md).
