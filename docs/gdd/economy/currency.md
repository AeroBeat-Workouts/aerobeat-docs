# Workout Points (WP) Economy

!!! note "Status (2026-12-01)"
    Planned, not built. The game has no Workout Points, wallet or shop. The live game is version 0.0.158. See [AeroBeat status](../../architecture/status-2026-11.md) for what is real today.

**Workout Points (WP)** are a planned in-game currency. Athletes would earn them by working out and spend them on cosmetic unlocks in the [Locker Room](../meta/locker_room.md).

## Goal

WP should reward consistency and effort (time played), not only skill.

## Earning WP

WP would be counted at the end of every completed workout session.

`WP earned = 10 × minutes played × effort multiplier + accuracy bonus`

- **Base rate:** 10 WP per minute of active play, rounded down to whole minutes.
- **Effort multiplier:** 1.0× to 2.0×, higher for harder charts.
- **Accuracy bonus:** +50 WP if session accuracy is above 90%.

!!! warning "Effort multiplier needs a redesign"
    An earlier draft keyed the multiplier to a chosen difficulty (Easy 1.0×, Normal 1.2×, Hard 1.5×, Pro 2.0×). Under the planned [athlete score](../../architecture/athlete-score.md), athletes do not pick a difficulty. The game picks charts for them and can switch charts mid-song. A future multiplier would have to come from the chart stars actually played (Easy is 2 stars, ExpertPlus is 6), not from a menu choice.

### Examples (with the old fixed multipliers)

| Session | Minutes | Multiplier | Accuracy | Calculation | WP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Quick warm-up | 10 | 1.0× | 85% | 10 × 10 × 1.0 + 0 | 100 |
| Standard workout | 30 | 1.2× | 92% | 10 × 30 × 1.2 + 50 | 410 |
| Intense session | 45 | 1.5× | 95% | 10 × 45 × 1.5 + 50 | 725 |

## Spending WP

WP would unlock official cosmetic items. Launch scope:

- WP is the only progression currency.
- No premium currency, battle pass or large rotating shop.
- A small curated set of official unlocks is enough.
- Weekly rotations and consumable boosters are later options.

| Rarity | Cost | Rough play time | Example items |
| :--- | :--- | :--- | :--- |
| Common | 500 WP | about 30 minutes | Basic colours, wristbands |
| Uncommon | 2,500 WP | about 3 hours | Patterned textures, sunglasses |
| Rare | 10,000 WP | about 2 weeks | Glowing materials, neon gloves |
| Legendary | 50,000 WP | about 2 months | Particle auras, complex models |

## Risks

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| Cheating | An athlete edits local data to grant WP. | Keep the wallet on the server. The browser only shows a cached copy. |
| Inflation | Heavy players pile up WP with nothing to buy. | Optional sinks later, such as short-lived visual effects. |
| Content drought | Athletes unlock everything too fast. | A small weekly featured set. |
| Community copies | A creator releases a free copy of a paid item. | Separate IDs for official and community items. The shop lists official items only. |
| Pay-to-win | Cosmetics block the view or change hit areas. | Cosmetics never change colliders. Size and complexity limits apply during play. |
