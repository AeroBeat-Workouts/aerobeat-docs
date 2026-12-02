# Accessibility Modifiers

!!! note "Status (2026-12-01)"
    Mostly planned. A **modifier** changes how a chart plays without changing the song. The live game (version 0.0.158) exposes only one of them in its menus: turning **obstacles** on or off. Its Game Setup also has tuning settings such as knee-strike chance, Boxing heights and hit-area sizes; see [Athlete preferences](../meta/preferences.md).

## What exists

| Modifier | State |
| :--- | :--- |
| **No obstacles:** turns off walls to dodge; in Boxing it also removes squat and weave prompts | **Live** (the Obstacles on/off setting) |
| **No squats:** removes Boxing squat prompts | Supported by the chart loader (`aerobeat-web-content`); not offered as a separate option (Obstacles off removes squats and weaves together) |
| **No weaves:** removes Boxing weave-left and weave-right prompts | Same as no squats |

## Planned

- **No arrows:** Flow ignores swing direction but keeps timing.
- **No bombs:** removes Flow bombs.
- **No guidance objects:** hides Flow arcs and other visual-only helpers.
- **Zen mode:** no scoring pressure; just play.
- **Hit streak:** shows a hit-streak counter during play.
- **Practice mode:** scrub the song timeline while paused. Practice runs earn no [Workout Points](../economy/currency.md).

Modifiers that remove notes would not change the [athlete score](../../architecture/athlete-score.md); modifiers such as no obstacles still count, because they do not change hits.
