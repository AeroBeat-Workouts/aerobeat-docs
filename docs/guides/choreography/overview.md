# Choreography Overview

Choreography is the set of moves an athlete makes to a song. In AeroBeat, choreography lives in **charts**. A chart is one playable difficulty of one song in one mode. Facts are as of 2026-12-01.

AeroBeat has two modes:

- [Boxing](boxing.md): punches, guards, squats, weaves and optional knee strikes.
- [Flow](flow.md): slice notes with two sabers on a 4 × 3 grid, Beat Saber style.

## Where charts come from

Nobody writes AeroBeat charts by hand today. There is no chart editor. Every chart is **converted** from a Beat Saber map by fixed rules:

1. **BeatSaver maps (live).** An athlete imports a map from BeatSaver or a local ZIP. The browser converts it. See the [Creator Quickstart](../modding_quickstart.md).
2. **Generated maps (live on the server).** For songs with no map, the chart service runs **bsgen**, an AI model that makes a Beat Saber map from the audio. The server then converts that map with the same rules. The live game cannot request these yet. See [Generated Chart Service API](../../architecture/generated-chart-service-api.md).

For each Standard difficulty of a map, the conversion writes one Flow chart and two Boxing charts (without and with knee strikes). They share one song and one audio file.

So the "choreographer" for most songs is the original Beat Saber mapper, or bsgen. AeroBeat's job is to translate that map into moves that are safe and readable for a webcam or a VR headset.

## How people shape the choreography

You cannot edit a chart note by note. You can shape it in these ways:

- **Pick good source maps.** The conversion keeps the timing and placement of the source. A clean, readable map gives a clean chart. Curator agents choose songs and maps for the daily playlists; see [Playlists and curation](../../architecture/playlists-and-curation.md).
- **Tune Boxing at import.** Game Setup has knee-strike chance, guard spacing, a minimum gap between same-hand moves, and hand switching for repeated punches. They apply when a song is imported or reimported. See [Boxing](boxing.md).
- **Change the rules.** Engineers change the converter in `aerobeat-web-content-authoring`. The rules are written down in [BeatSaver to Boxing](../../architecture/beatsaver-boxing-v1-conversion.md) and [BeatSaver to Flow](../../architecture/beatsaver-flow-v1-conversion.md).

## What good choreography means here

- **Readable on camera.** A webcam sees about 7–15 body poses per second and cannot see depth. Moves must be clear in two dimensions.
- **Safe and repeatable.** Leave time between moves. Avoid long runs on one arm.
- **Fits the athlete.** Targets sit on a grid sized from the athlete's own T-pose, so the same chart fits a child and a tall adult. See [Calibration](../calibration.md).

## Planned

- **Athlete score:** the game will pick, and switch between, difficulties during a song from the athlete's rating. Athletes will no longer choose a difficulty. See [Athlete score](../../architecture/athlete-score.md).
- **VR chart profiles:** separate conversions tuned for VR, for example a Flow chart that keeps crossed-hand notes. See [VR and webcam input](../../architecture/vr-and-webcam-input.md#planned-work).
