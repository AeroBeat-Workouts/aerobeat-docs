# AeroBeat: Concept Overview

AeroBeat is a **free browser fitness rhythm game**. You play with your whole body in front of an ordinary webcam. You can play any song that has a Beat Saber map, and the chart service can make charts for songs that don't.

## High concept

> **A real workout to any song, from a browser tab and a camera you already own.**

1. **No install, no hardware.** A phone or laptop and its camera are enough. The game is a web page.
2. **Two modes:** **Flow** and **Boxing**.
3. **Any song:** import Beat Saber maps from BeatSaver. Generated charts cover songs with no map (built on the server, not yet in the game).
4. **Free to play:** the game is free. An optional paid tier, AeroBeat Premium, raises limits on generated charts.

## Product pillars

### Accessibility first through camera play

Athletes start with hardware they already own. Body tracking runs in the browser, and video never leaves the device. Menus can also be used with mouse or touch, but gameplay is camera only.

### Fitness-first choreography

Flow and Boxing were chosen because they read well on camera and give a real cardio workout. Flow is about continuous arm movement. Boxing is about strikes, guards and full-body dodges.

### Any song, honestly converted

Beat Saber maps are written for VR sabers. AeroBeat converts them into movements that work for a camera and a standing athlete. The conversion rules are public: [Flow](../architecture/beatsaver-flow-v1-conversion.md) and [Boxing](../architecture/beatsaver-boxing-v1-conversion.md).

### AeroBeat owns its accounts

Sign-in and payment use outside providers (Cognito, Stripe), but the athlete record and tier belong to AeroBeat. Future progression features can build on that record. See [Account, Identity, and Entitlements](../architecture/account-identity-and-entitlements.md).

## Platforms

- **Now:** any modern browser on phone, tablet or computer, with a webcam.
- **Experimental:** the new 3D menu can enter VR through WebXR. Gameplay is still designed for a flat screen and a camera.
- **Dropped:** separate native PC, mobile and VR apps. The Godot desktop prototype is in the [archive](../archive/godot-era/README.md).

## Out of scope

- Dance and Step modes.
- Controllers, keyboards, JoyCon and other non-camera gameplay input.
- A mod.io catalog and per-workout purchases of "premium workouts".
- Hand-authored "workout packages" with coaching and bundled environments.

## Ideas for later

These appear in the Game Design section as design ideas. None are built:

- Workout Points, streaks and goals ([Gamification](gamification/overview.md)).
- Profile hub and Locker Room cosmetics ([Profile](meta/profile.md), [Locker Room](meta/locker_room.md)).
- Crews and other social features ([Crews](social/crews.md)).
- Playlists of songs.
