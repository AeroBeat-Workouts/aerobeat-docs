# Digital Stores and Arcade Editions

!!! note "Status (2026-12-01)"
    Planned, not scheduled. AeroBeat ships only as a browser game today. No store, native app or arcade build exists or is planned yet.

## Where AeroBeat ships today

- **Browser game, live:** <https://www.aerobeat-workouts.com>, version 0.0.158. Nothing to install. Webcam play on phones, tablets and computers.
- **VR, built but not released:** VR gameplay with Quest controllers or tracked hands is merged on `main` of `aerobeat-web-assembly`. It runs in the headset's browser (WebXR), so it needs no store build either. See [VR and webcam input](../../architecture/vr-and-webcam-input.md).

## A path to installers later

From release **0.1.0**, each release is also published as a **GitHub Release** on `aerobeat-web-assembly`. Its artifact is the static game build. A future installer or store package could be built from that artifact instead of a separate build. See [Release process](../../operations/release-process.md).

## How a store or arcade edition might differ

A store or arcade edition may differ from the browser game in:

- content curation (for example, only curated playlists)
- music and brand licensing
- packaging and platform-specific controls
- moderation and distribution rules

App-store and mobile rules on user-made content are real pressures, but they are planning concerns, not settled blockers.

Read this page as future planning, not a promise of store releases.
