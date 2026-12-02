# Athlete Profile Hub

!!! note "Status (2026-12-01)"
    Planned, not built. The live game (version 0.0.158) has no profile screen. Sign-in, tiers, activity records and the athlete score exist on the server, but the game does not show them yet. See [AeroBeat status](../../architecture/status-2026-11.md).

The **profile hub** is a planned screen for identity, continuity and simple progress. It should be useful in the first week without pretending AeroBeat is a social network or an analytics suite.

It answers three questions:

1. Who am I in AeroBeat?
2. What have I done recently?
3. Am I on track this week?

## What the server already has

- **Account and tier** (live): email or Google sign-in; guest, free, paid or admin. See [Account, identity and entitlements](../../architecture/account-identity-and-entitlements.md).
- **Activity** (live): plays recorded through `/v1/activity`.
- **Athlete score** (API live, game not wired): a 0–100 skill number and, for paid athletes, rating history. See [Athlete score](../../architecture/athlete-score.md).
- **Community totals** (API live, not shown in the game): weekly athletes, plays, minutes and punches across all athletes. Only totals, never individuals.

## Planned contents

**Identity card**

- display name and join date
- athlete score
- current [Workout Points](../economy/currency.md) balance and streak (once those exist)

No public bio, follower counts or searchable profiles.

**Weekly progress**

- weekly goal and progress, in plain words: `2 / 3 workout days`, `Weekly goal complete`, `4-week streak`

**Lifetime stats**

- workouts completed, active minutes, Boxing versus Flow mix
- keep it small and trustworthy, not a giant dashboard

**Recent history**

- a short list: date, playlist or song, mode, duration

**Links** to [preferences](preferences.md) and, later, the [Locker Room](locker_room.md).

## Not in the first version

- paid analytics panes, trend graphs, heatmaps
- health-platform sync and CSV export
- public profile sharing
- body metrics

## UX notes

- Reachable from the main menu.
- Loads fast and copes with a slow network.
- For guests, shows what signing in adds without blocking free play.

## Related

- [Gamification and habit building](../gamification/overview.md)
- [V1 account and retention behaviour (historical, Godot era)](../../archive/godot-era/architecture/v1-account-retention-behavior.md)
