# Gameplay Core: Flow

Flow is the second official AeroBeat v1 gameplay feature.

## Core loop

1. Flow gameplay uses a calibrated athlete-relative 4x3 play grid.
2. Each wrist holds a virtual saber. The athlete slices each note with the saber of the matching colour, in time with the music.
3. Arrow notes must be sliced in the arrow's direction. Dot notes only need a hit.
4. A clean slice is Great. A near miss that keeps the combo is Almost.
5. Successful reads maintain combo and support a smooth full-body workout rhythm.

## Scope notes for this slice

- official gameplay input is **camera only**
- Flow remains an active retained feature
- the old portal/placement authored model is not current product truth
- broader device/input permutations can stay future-facing, not official v1 parity claims

## Mechanics emphasis

- saber colliders on a calibrated 4×3 grid
- swing-direction checks for arrow notes
- bombs as wrist-space hazards to avoid
- obstacles as nose-space occupancy bans
- arcs/sliders as guidance-only visuals in v1
- movement that stays readable for a phone or laptop camera

## BeatSaver conversion reference

For the canonical BeatSaver-to-Flow v1 conversion rules, object treatment, frozen burst schema, and still-open implementation seams, see:

- [BeatSaver to AeroBeat Flow v1 Conversion](../../architecture/beatsaver-flow-v1-conversion.md)

This gameplay page stays focused on the feature itself; the conversion contract lives in Architecture.
