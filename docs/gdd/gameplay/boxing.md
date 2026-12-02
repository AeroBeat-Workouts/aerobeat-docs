# Gameplay Core: Boxing

Boxing is one of the two official AeroBeat v1 gameplay features.

## Core loop

1. Boxing beats arrive in time with the music.
2. The athlete throws timed straights, hooks, uppercuts, guards, squats, and weaves as authored by the chart. Knee strikes are an optional setting (Game Setup → knee-strike chance).
3. Successful reads maintain combo and reinforce workout flow.
4. The workout emphasizes cardio, rhythm, and readable movement patterns.

## Scope notes

- In the live game (0.0.158), gameplay input is **camera only**.
- VR play with Quest controllers or tracked hands is built on `main` but not released (as of 2026-12-01). See [VR and webcam input](../../architecture/vr-and-webcam-input.md).
- Boxing is designed around movement a camera can read.
- Charts name each move (the `straight_*`, `hook_*`, `uppercut_*`, `guard`, `squat` and `weave_*` families below); they do not place targets by hand.

## Current mechanics emphasis

- handed `straight_*`, `hook_*`, and `uppercut_*` strikes
- `guard`, `squat`, and `weave_*` movement prompts
- optional knee strikes, which need both knees visible during calibration
- one Boxing mode: the game picks the knee-strike chart (`boxing_collider_knee_v1`) when knee strikes are on, and the plain chart (`boxing_collider_v1`) when they are off

The older Boxing Lanes and Boxing Grid modes are no longer offered. The game keeps them hidden only so that songs stored with those modes still play.

## BeatSaver conversion reference

For the canonical BeatSaver-to-Boxing v1 conversion rules, ignored objects, and unresolved source edge cases, see:

- [BeatSaver to AeroBeat Boxing v1 Conversion](../../architecture/beatsaver-boxing-v1-conversion.md)

This gameplay page stays focused on the feature itself; the conversion contract lives in Architecture.

## Wording guardrails

When describing Boxing, prefer language that supports the current product thesis:

- camera-first gameplay: webcam play is the default and the only input in the live game
- the browser game on phones and computers
- semantic Boxing chart vocabulary aligned to `straight_*`, `hook_*`, `uppercut_*`, `guard`, `squat`, and `weave_*`
- VR (Quest controllers or tracked hands) as built on `main` but not released, until a release ships it
