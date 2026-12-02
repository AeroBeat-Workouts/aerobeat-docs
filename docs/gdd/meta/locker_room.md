# The Locker Room (Customization and Shop)

!!! note "Status (2026-12-01)"
    Planned, not built. The game has no avatar, cosmetics, wallet or shop. The only look an athlete can change today is the 3D menu **theme**, and only on the `menu-integration` branch (not live). See [Themes and theme kit](../../architecture/themes-and-theme-kit.md) and [AeroBeat status](../../architecture/status-2026-11.md).

The **Locker Room** is a planned 3D space where athletes dress an avatar. It would be both an inventory and a shop that sells cosmetics for [Workout Points (WP)](../economy/currency.md).

## Overview

- **Purpose:** customize an avatar and spend WP.
- **View:** a 3D fitting room.
- **Online only for purchases:** the server owns the wallet.

## Layout

- **Stage (centre):** the athlete's avatar. Drag to rotate, pinch or scroll to zoom, a button to reset the view.
- **Category rack (left):** body slots: head, face, torso, hands, legs, feet, accessories.
- **Shelf (right):** items for the chosen slot, with "Owned" and "Shop" tabs. Each card shows a thumbnail, its state (equipped, owned or price), a rarity border and a paid-tier icon if it needs AeroBeat Premium.

## Try before you buy

1. Selecting an unowned item puts it on the avatar for a preview.
2. A Buy button appears.
3. Leaving the slot or the room undoes the preview unless the athlete bought it.

If two items conflict (for example a full helmet and sunglasses), equipping one removes the other and a short message says so.

Athletes may nudge an accessory's position, rotation and scale so it fits their avatar. The offsets are saved per avatar and item on the athlete's account.

## Buying

1. Select an item and preview it.
2. The Buy button is disabled if the wallet is short.
3. Hold Buy for 1 second to confirm. This prevents accidental spending.
4. The browser asks the API to buy. The server checks funds, takes the WP and adds the item.
5. The item shows as owned.

No shop routes exist in the API today.

## Paid-tier items

Some cosmetics would need the paid tier (AeroBeat Premium). Paid athletes still spend WP on them: the tier gives access, not the item. Free athletes see them locked or hidden.

## Offline

The wallet lives on the server. Offline, the Shop tab is hidden and only owned items can be equipped.
