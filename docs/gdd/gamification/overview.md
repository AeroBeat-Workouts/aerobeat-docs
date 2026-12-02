# Gamification and Habit Building

!!! note "Status (2026-12-01)"
    Planned, not built. The live game (version 0.0.158) has no points, goals or streaks. See [AeroBeat status](../../architecture/status-2026-11.md) for what is real today.

AeroBeat should reward **consistency first**. The retention loop should stay small and honest.

## What exists today that this builds on

- **Daily playlists (server live):** one free curated playlist every day. A daily playlist is a natural "show up today" goal. See [Playlists and curation](../../architecture/playlists-and-curation.md).
- **Activity records (server live):** the API records plays (`/v1/activity`). The `menu-integration` branch sends them; the live game does not.
- **Community totals (API live, not shown in the game):** `GET /v1/community` returns weekly athletes, plays, minutes and punches, globally and per playlist, song or country. See [Generated Chart Service API](../../architecture/generated-chart-service-api.md).
- **Athlete score (API live, game not wired):** a 0–100 skill number. See [Athlete score](../../architecture/athlete-score.md).

## Planned launch loop

- **[Workout Points (WP)](../economy/currency.md):** the single progression currency. It rewards completed workouts and makes progress visible. No large shop, premium currency or battle pass.
- **Weekly goals:** for example, "work out 3 days this week" or "finish 4 sessions this week".
- **Streaks:** a weekly consistency streak, not a fragile daily-login streak. No paid streak repair.
- **Variety goals:** nudge athletes to try both Boxing and Flow.

## Deferred

These may help later, but they should not shape the launch loop:

- global leaderboards
- [crews](../social/crews.md) and social accountability
- premium currency, battle passes, seasonal tracks, rotating shops

Add them only after the base workout loop and simple progression are proven.

## Historical reference

The Godot-era prototype had longer retention plans. They are kept for history only and do not describe the current game:

- [Account and retention feature phasing (historical)](../../archive/godot-era/architecture/account-retention-phasing.md)
