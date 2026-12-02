# Difficulty Modifiers

!!! note "Status (2026-12-01)"
    Planned, not built. None of these modifiers exist in the game. The live game (version 0.0.158) still has a difficulty select. The planned [athlete score](../../architecture/athlete-score.md) removes that choice: the game will pick the chart that suits the athlete and can switch charts mid-song. Modifiers below would tune a run on top of that, not replace it.

A **difficulty modifier** changes how hard a run feels without changing the chart. Ideas for **Boxing** and **Flow**:

- **Wide timing window:** a more forgiving hit window.
- **Tight timing window:** a stricter hit window.
- **Ghost targets:** targets fade out as they approach.
- **Speed up:** targets and obstacles travel faster.
- **Slow down:** targets and obstacles travel slower.
- **Arcade mode:** a health bar; the run fails when it empties.
- **Hardcore mode:** mistakes restart the song.

Open question: how each modifier interacts with the athlete score. Any modifier that changes hit rate (timing windows, speed, ghost targets) would need to be excluded from rating updates or accounted for.
