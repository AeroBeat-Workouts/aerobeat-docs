# Accessibility Guide

AeroBeat should work for many bodies and spaces. This page lists the settings that exist today to make play easier or gentler, and what is only planned. Facts are as of 2026-12-01.

- **Live:** the game at <https://www.aerobeat-workouts.com>, version 0.0.158. You play with a webcam.
- **Built, not live:** VR play and the new 3D menu. They run on review pages only.
- **Planned:** everything marked planned below.

## Settings in the live game

The live game has a **Game Setup** section in its settings drawer. These options help with comfort and access. Settings are saved in your browser.

| Setting | What it does | When it applies |
| :--- | :--- | :--- |
| **Obstacles** (on/off, default on) | Turns off walls you must dodge with your head. In Boxing this also removes squat and weave prompts, because the game treats them as obstacles. | Next run |
| **Knee strikes** (on/off) | Picks the Boxing chart with or without knee strikes. Turn it off if you cannot lift your knees, or if the camera cannot see your knees. With it on, calibration needs both knees visible, even at 0% chance. | Next run |
| **Knee strike chance (%)** (default 0) | How many guards in the knee chart become knee strikes. | Next song import or **Reimport** |
| **Boxing heights from calibrated shoulders** | Five offsets (Straight Punch, Hook, Uppercut, Guard, Knee Strike) that move each target up or down from your shoulder height. Use them to bring targets into a comfortable range. | Live, during play |
| **Guard spacing**, **Minimum gap between same-hand beats (ms)** | Leave more time between Boxing moves, so the chart is less dense. | Next import or Reimport |
| **Repeated punch: switch hand (%)**, **Repeated guards: replace with punch (%)** | Spread repeated work across both arms, or swap long guard runs for punches. Default 0. | Next import or Reimport |
| **Note appearance: custom distance** | Changes how far away notes appear, which changes how much warning you get. | Next run |
| **Show 4 × 3 grid**, **Nose marker** | Show the play grid and where the game thinks your head is. Useful while learning. | Live |
| **Collider scale** (separate for the Flow saber, Boxing glove and Boxing knee pad) | Makes the area that counts as a hit larger or smaller. | Next run |

Each downloaded song also lets you pick its **difficulty**. Easier difficulties have fewer notes.

Two more things help everyone:

- **Calibration fits you.** The play grid is sized from your own T-pose (arms straight out). See [Calibration](calibration.md).
- **Test mode** plays a song with no camera and no score, so you can preview a chart before you try it.

## VR comfort (built, not live)

VR play with a Quest headset is built but not released. It runs on review pages. As of 2026-12-01:

- VR uses your real floor and height, and a short controller T-pose to fit the targets to your arm span.
- You can recalibrate from the pause menu. **B or Y** pauses; **A or X** resumes.
- VR Boxing always uses the chart **without** knee strikes.
- Controllers are the main VR input. Tracked hands also work, but can drop out during fast punches.
- Squat depth for weaves is not measured in VR yet.

Details: [VR and webcam input](../architecture/vr-and-webcam-input.md).

## Planned

None of these exist in the game yet:

- **No squats** and **no weaves** as separate options. The chart loader already supports them, but the game does not offer them. Today, turning **Obstacles** off removes both together.
- A **seated mode** with its own calibration.
- **Adaptive difficulty.** The planned [athlete score](../architecture/athlete-score.md) will pick and switch charts from how you play, instead of a difficulty menu.
- **Reduced motion** for the new 3D menu. The menu code shortens theme effects when your device asks for reduced motion, but that menu is not in the live game. See [Themes and theme kit](../architecture/themes-and-theme-kit.md).
- Other input devices (gamepads, keyboard-only play, adaptive controllers).
- A "zen" or low-pressure mode.

Design ideas for these are on [Accessibility Modifiers](../gdd/modifiers/accessibility.md).
