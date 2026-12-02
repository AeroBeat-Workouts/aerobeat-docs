# Boxing Choreography

This page explains what a Boxing chart contains, how it is made from a Beat Saber map, and how knee strikes work. Facts are as of 2026-12-01, checked against `aerobeat-web-content-authoring` (the converter).

- **Live (game 0.0.158):** webcam Boxing with straights, hooks, uppercuts, guards, squats, weaves and optional knee strikes.
- **Built, not live:** VR Boxing with Quest controllers. It plays the chart without knees. See [VR and webcam input](../../architecture/vr-and-webcam-input.md).
- **Planned:** a chart editor. Today every chart comes from conversion; see the [Choreography overview](overview.md).

## Terms

- **Beat:** one event in a chart: a punch, a guard, a knee strike or an obstacle. (The word is used for chart events, not musical beats.)
- **Cell:** one square of the 4 × 3 play grid, numbered 0–11 from the top left. The top row is 0–3, the middle row 4–7, the bottom row 8–11. Each cell is split into finer **subcells** for hit checks.
- **Obstacle:** something to avoid with the head. In Boxing that is a **squat** or a **weave** (lean left or right).

## The moves

| Move | Chart type | Hands |
| :--- | :--- | :--- |
| Straight punch | `straight_left`, `straight_right` | One |
| Hook | `hook_left`, `hook_right` | One |
| Uppercut | `uppercut_left`, `uppercut_right` | One |
| Guard | `guard` | Both |
| Knee strike | `knee_left`, `knee_right` | Neither (a leg) |
| Squat | `squat` | Head goes low |
| Weave | `weave_left`, `weave_right` | Head leans to one side |

## Two charts per difficulty

Each imported difficulty gets two Boxing charts. They share the song, the audio and the same source map.

| Chart | Ruleset ID | Knee strikes |
| :--- | :--- | :--- |
| Boxing | `boxing_collider_v1` | Never |
| Boxing with knees | `boxing_collider_knee_v1` | Some guards become knee strikes |

The **Knee strikes** setting in Game Setup chooses which chart a run uses. VR always uses the chart without knees.

Songs imported before both charts existed have only one Boxing chart. **Reimport** the song to get both.

## How a map becomes Boxing beats

The full rules are in [BeatSaver to Boxing](../../architecture/beatsaver-boxing-v1-conversion.md). In short:

1. **Single notes become punches by row.** Top row → uppercut, middle row → straight, bottom row → hook. The note's colour picks the hand.
2. **Both hands at once become a guard.**
3. **Walls become squats or weaves.** More wall on the left → weave right; more on the right → weave left; even → squat.
4. **Bombs and arcs are dropped.** Burst sliders become a short run of alternating punches.
5. **Spacing rules thin the chart.** Punches are kept at least a minimum time apart, and no punch is placed while a squat or weave is up.

The result is deterministic: the same map and settings always give the same chart.

## Knee strikes

Knee strikes exist only in the `boxing_collider_knee_v1` chart.

- They replace **guards**. At import, each guard is turned into a knee strike with the chance set in **Knee strike chance (%)** (default 0%).
- Legs alternate, starting with the left knee.
- A left knee targets cell 9 and a right knee cell 10: the two middle cells of the bottom row.
- A knee strike is dropped if a squat or weave is active at that moment, or if its target is blocked.
- The knee chart is written even at 0%. It then matches the plain chart, but calibration still asks to see both knees.

To change the chance for a song you already have, change the setting and **Reimport** the song.

## The chart format

A Boxing chart is a JSON record with the schema `aerobeat.chart.boxing.v1`. It is stored inside the song package in the browser. A trimmed example:

```json
{
  "schemaId": "aerobeat.chart.boxing.v1",
  "chartId": "ab-chart-<song>-boxing-collider-knee-expert",
  "mode": "boxing",
  "difficulty": "Expert",
  "prototype": { "rulesetId": "boxing_collider_knee_v1", "contentHash": "sha256:..." },
  "beats": [
    { "start": 4, "type": "straight_left",
      "spatialTarget": { "targetCell": 5, "acceptedSubcells": [ ... ] },
      "timingWindowMs": 180, "evidenceFreshnessMs": 150 },
    { "start": 6, "type": "guard",
      "guardTarget": { "leftCell": 5, "rightCell": 6 } },
    { "start": 8, "type": "knee_left",
      "spatialTarget": { "targetCell": 9, "acceptedSubcells": [ ... ] } },
    { "start": 10, "end": 12, "type": "squat",
      "blockedCells": [ ... ],
      "checkpoint": { "kind": "instantaneous", "noseSafeCells": [ ... ] } }
  ]
}
```

- `start` and `end` are in song beats, from the source map.
- Punches and knees name one target cell. Guards name one cell per hand.
- Squats and weaves list the cells the head must stay out of, and the safe cells for the nose.
- Each beat also carries an event ID and the IDs of the source notes it came from. The full conversion trace is kept beside the chart, not in it.
- A chart holds only moves, targets and timing. The look of the scene is not part of it.

The exact shape is owned by `aerobeat-web-content-authoring` and checked by its validator. Trust the code over this example.

## Boxing settings applied at import

These Game Setup settings change the chart itself, so they apply on the next import or **Reimport**:

- **Guard spacing**
- **Minimum gap between same-hand beats (ms)** (default 0)
- **Repeated punch: switch hand (%)** and **Repeated guards: replace with punch (%)** (default 0)
- **Knee strike chance (%)** (default 0)

At their defaults a song's charts do not change. **Boxing heights** and **Obstacles** apply at play time instead. See the [Accessibility Guide](../accessibility.md).

## Good Boxing choreography

- Moves a webcam can read: clear straights, hooks and uppercuts, not tiny wrist flicks.
- Enough rest between punches on the same arm.
- Squats and weaves with a clear warning, and no punches while the head is moving out of the way.
- Knee strikes only for athletes who choose them, with both knees in view.
