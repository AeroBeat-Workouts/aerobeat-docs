# For Software Engineers

All AeroBeat code is **MIT**: the `aerobeat-web-*` browser packages, `aerobeat-bsgen-service`, the `aerobeat-vendor-*` server repos, `aerobeat-website`, `aerobeat-e2e-testing`, and the code and config in `aerobeat-docs`.

## What MIT lets you do

- Use the code for any purpose, including commercial products.
- Change it, and keep your changes private if you want.
- Copy it into other projects, under any license you choose for your own work.

## What MIT asks of you

- Keep the copyright notice and the license text (`Copyright (c) 2026 Gambit Games LLC`) with any copy or substantial part of the code.
- The code comes with no warranty.

## What MIT does not give you

- **The name and branding.** AeroBeat, the AeroBeat logo and AeroBeat art are trademarks of Gambit Games LLC. The open-source license covers the code only and grants no right to use the AeroBeat name or branding; forks must use a different name.
- **The art.** Models, images, audio and branding are CC BY-NC 4.0, not MIT. Check for a `LICENSE-ASSETS.md` in the repo. A commercial fork must replace them with its own.
- **Third-party code and data.** These keep their own licenses. The main ones today:
    - PlayCanvas (MIT), the 3D engine.
    - `@mediapipe/tasks-vision` and the Pose Landmarker model (Apache 2.0, Google).
    - `fflate` (MIT), `esbuild` (MIT) and the AWS SDK (Apache 2.0).
    - `@ffmpeg/core` (GPL-2.0-or-later), used by `aerobeat-web-content-authoring` to encode audio. Check its terms before you ship it.
    - Fonts (SIL OFL 1.1, GUST Font License) under `aerobeat-web-assembly/design/`.
    - The chart generator `gambit-bsgen` is a fork of bsgen and stays **AGPL-3.0**. `aerobeat-bsgen-service` runs it as a separate program.
