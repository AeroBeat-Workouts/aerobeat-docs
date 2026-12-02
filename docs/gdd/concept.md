# AeroBeat: Concept Overview

AeroBeat is a **free browser fitness rhythm game**. You play with your whole body in front of an ordinary webcam. You can play any song that has a Beat Saber map. A chart service can also make charts for songs that have no map. A **chart** is the set of notes for one song at one difficulty in one mode.

Facts on this page are as of 2026-12-02. For the full picture of what is live, see [AeroBeat status](../architecture/status-2026-11.md).

## High concept

> **A real workout to any song, from a browser tab and a camera you already own.**

1. **No install, no special hardware.** A phone or laptop and its camera are enough. The game is a web page.
2. **Two modes:** **Flow** and **Boxing**.
3. **A free workout every day:** one curated daily playlist of 3–4 songs (about 20 minutes) for everyone, including guests.
4. **Any song:** import Beat Saber maps from BeatSaver or a local ZIP. Generated charts cover songs with no map.
5. **Free to play, with an optional paid tier.** AeroBeat Premium adds a song library (12 new songs a day), the archive of past daily playlists, and a personal "For You" group of playlists. See [Playlists and curation](../architecture/playlists-and-curation.md).

## What is live, built and planned

- **Live today (game 0.0.158 on <https://www.aerobeat-workouts.com>):** webcam play in Flow and Boxing, BeatSaver and ZIP import, a local song library and Test mode, all behind a flat menu.
- **Live on the server only:** daily playlists, generated charts, accounts and payment. The live game does not call them yet.
- **Built, not yet live:**
    - The 3D menu with swappable themes, which loads the daily playlist from the server. It is on the `menu-integration` branch and on the review site.
    - VR play on Meta Quest.
    - Sign-in in the game, and the game picking chart difficulty from an athlete score.
    - All of these are in the first versioned release, 0.1.0. As of 2026-12-02 it is a candidate that has not passed its release checks and is not published.
- **Planned:** paid playlist features in the game. See the [roadmap](roadmap/future-roadmap.md).

## Product pillars

### Accessibility first through camera play

Athletes start with hardware they already own. Body tracking runs in the browser, and video never leaves the device. Menus also work with mouse or touch. Camera play stays the default. VR is an extra way to play for athletes who own a headset.

### Fitness-first choreography

Flow and Boxing were chosen because they read well on camera and give a real cardio workout. Flow is about continuous arm movement. Boxing is about strikes, guards and full-body dodges.

### Any song, honestly converted

Beat Saber maps are written for VR sabers. AeroBeat converts them into movements that work for a camera and a standing athlete. The conversion rules are public: [Flow](../architecture/beatsaver-flow-v1-conversion.md) and [Boxing](../architecture/beatsaver-boxing-v1-conversion.md).

### No difficulty menu (planned)

The game will measure each athlete's skill as an **athlete score** and pick the chart difficulty for them, even switching charts mid-song. The rating code and API are built; the game does not use them yet. See [Athlete score](../architecture/athlete-score.md).

### AeroBeat owns its accounts

Sign-in and payment use outside providers (Amazon Cognito, Stripe), but the athlete record and tier belong to AeroBeat. See [Account, Identity, and Entitlements](../architecture/account-identity-and-entitlements.md).

## Platforms

- **Live:** any modern browser on phone, tablet or computer, with a webcam.
- **Built, not released:** VR play in the Meta Quest browser through WebXR, with controllers or tracked hands and no camera. See [VR and webcam input](../architecture/vr-and-webcam-input.md).
- **Dropped:** separate native PC, mobile and VR apps. The earlier Godot desktop prototype is kept in the [Godot-era archive](../archive/godot-era/README.md) (historical).

## Out of scope

- Dance and Step modes.
- Keyboards, JoyCon and other gamepads as gameplay input. Quest controllers are the only controllers, and only in VR.
- A mod.io catalog and per-workout purchases of "premium workouts".
- Hand-authored workout bundles with coaching and bundled scenery.

## Ideas for later

These appear in the Game Design section as design ideas. None are built:

- Workout Points, streaks and goals ([Gamification](gamification/overview.md)).
- Profile hub and Locker Room cosmetics ([Profile](meta/profile.md), [Locker Room](meta/locker_room.md)).
- Crews and other social features ([Crews](social/crews.md)).
