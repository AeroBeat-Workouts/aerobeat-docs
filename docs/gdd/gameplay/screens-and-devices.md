# Screens and Devices

AeroBeat runs in a web browser, so the same game reaches phones, computers and VR headsets. This page says what the athlete sees on each, and what is live, built or planned. Facts are as of 2026-12-01.

## Where you can play

| Device | How you play | State |
| :--- | :--- | :--- |
| Computer (webcam) | Stand in front of the camera; the browser tracks your body. | **Live** (game 0.0.158). |
| Phone or tablet (webcam) | Same game in the phone browser, in landscape or portrait. | **Live.** Tracking is slower on phones (about 6–7 body readings a second), so it can feel delayed. |
| VR headset (Quest browser) | Controllers or tracked hands, no camera. | **Built** on `main` of `aerobeat-web-assembly`, not released. Runs on review pages. |

Details of both input paths are in [VR and webcam input](../../architecture/vr-and-webcam-input.md).

## What you see in a song

- **Flow:** notes fly toward you on a 4×3 grid fitted to your body. You slice them with two sabers.
- **Boxing:** strike targets arrive in the same body-fitted space. You punch, guard, squat and weave with two gloves.
- **Webcam play** shows a 3D track drawn over the space in front of you. The track stretches to fill tall portrait screens.
- **VR play** puts the same notes in the room around you, at real arm's-length distances.

The game used to offer two other Boxing views, "Lanes" and "Grid". They are hidden now and kept only so old saved songs still play.

## Menus

- **Live game (0.0.158):** a flat menu drawn in the page.
- **Built, not live:** a 3D menu you stand in, with swappable themes. It works with mouse, touch, webcam wrist pointing and VR controllers, and fits any window shape from ultra-wide to tall portrait. In VR, one session goes from the menu straight into a song. It runs in the real game only on the `menu-integration` branch, published for review at <https://www.aerobeat-workouts.com/review/integration/>. See [Themes and theme kit](../../architecture/themes-and-theme-kit.md).

## Planned

- Choosing VR or webcam automatically when the game loads (headset browsers would go straight to VR).
- A VR release, through the [release process](../../operations/release-process.md).

## History

The Godot prototype used "Portal View" and "Track View" as presentation names. They are not used now; the old page is in the [Godot-era archive](../../archive/godot-era/gdd/gameplay/view-modes.md).
