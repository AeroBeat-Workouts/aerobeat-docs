# Cosmetics

!!! note "Status (2026-12-01)"
    Planned, not built. The live game (0.0.158) has no avatar and no cosmetics. Nothing on this page exists in code. See [AeroBeat status](../architecture/status-2026-11.md) for what is real.

A **cosmetic** is an item that changes how something looks and nothing else: for example a hat, glasses or a small accessory on an avatar. This page records the rules any future cosmetic system must follow.

## What exists instead today

The closest real thing is **menu themes**. A theme changes the look of the new 3D menu (sky, ground, buttons) and never changes gameplay. Themes are built but not live; they run on review pages and the `menu-integration` branch. See [Themes and the theme kit](../architecture/themes-and-theme-kit.md).

## The one rule: cosmetics stay cosmetic

A cosmetic must never:

- change how hits are judged or scored;
- change what a chart contains;
- change input or calibration;
- run its own code inside the game;
- hide notes, targets or anything the athlete needs to read.

## How cosmetics would be offered

If cosmetics are built, they would be controlled by AeroBeat, not a public mod system:

- official items, unlocked by play or by a paid tier;
- tied to the athlete's account (see [Account, Identity, and Entitlements](../architecture/account-identity-and-entitlements.md));
- separate from songs and charts. A song package never carries cosmetics.

There is no public upload, mod loader or cosmetic SDK.

## Art guidance for later

If art is made before a final format exists:

- keep meshes light and silhouettes readable;
- use few materials and modest texture sizes (the game must run on a Quest 2 and on phones);
- build at real-world scale with a sensible pivot for attaching.

The exact file format, attachment points, store data and review steps will be written down only when the system is designed.

## History

The Godot prototype had a broader mod and avatar design. It is kept for history only and does not describe current plans:

- [UGC and modding architecture (historical)](../archive/godot-era/architecture/ugc_modding.md)
- [Avatar creation (historical)](../archive/godot-era/guides/avatar_creation.md)
