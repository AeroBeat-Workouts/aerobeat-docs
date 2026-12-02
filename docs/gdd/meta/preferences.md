# Athlete Preferences

This page lists the settings an athlete can change, and whether each one is live, built but not live, or planned. Facts are as of 2026-12-01. The live game is version 0.0.158.

## Live today: Game Setup

**Game Setup** is the settings section in the live game's side drawer. Settings are saved in the browser. The main groups:

- **Display helpers:** show the 4 × 3 grid, nose marker, visible tolerance range, visible collider radius, visible wrist obstacle radius, show collider volume.
- **Obstacles:** on or off.
- **Boxing:** knee strikes on or off, knee strike chance (%), heights from calibrated shoulders, guard spacing, and how repeated punches and guards are varied.
- **Hit areas (colliders):** size and offset for the Flow saber, the Boxing glove and the knee pad. "Collider" means the invisible shape that must touch a note to hit it.
- **Note appearance:** an optional custom distance at which notes appear.
- **Reset to default.**

The game also has music and sound volume, fullscreen, and camera calibration (a T-pose before play). In Test mode, Boxing charts offer a height recipe ("Balanced Height" or "Source Height").

These are tuning settings, mostly used for playtesting. The live game still has a difficulty select. The planned [athlete score](../../architecture/athlete-score.md) removes it: the game will pick charts for the athlete, so "preferred difficulty" will not be a setting.

## Built, not live: `menu-integration` branch

The `menu-integration` branch puts a new 3D menu in front of the real game. It is published for review at <https://www.aerobeat-workouts.com/review/integration/> and is not live. Its **Settings** place adds:

- **Theme picker (paid athletes only).** Paid and admin athletes pick their own menu theme. Guests and free athletes see the themes locked and get the default theme. Playing a playlist shows that playlist's theme. See [Themes and theme kit](../../architecture/themes-and-theme-kit.md).
- **Sign in and sign out.**
- **Privacy** (signed-in athletes): "Share my play data" turns [Capture Data](../../architecture/athlete-score.md#capture-data-motion-capture-per-run) on or off. "Show my country" controls whether the athlete counts toward per-country community totals.

The server side of both privacy choices is live (`PUT /v1/me/prefs`). Only this branch shows them.

## Planned

- **Per-playlist theme override** for paid athletes (turn off a playlist's own theme). The toggle is not built.
- **Preferred mode:** start in Boxing or Flow by default.
- **Accessibility modifiers** such as no squats or no weaves. See [Accessibility modifiers](../modifiers/accessibility.md).
- **Settings saved to the account** instead of only in the browser.
