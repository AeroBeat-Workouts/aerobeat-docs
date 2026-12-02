# Art Direction

AeroBeat's look is built around **menu themes**. A theme is a swappable 3D place the athlete stands in while choosing a workout: its sky, ground, scenery, the glass the buttons are made of, and small toys to play with. Every theme shares the same screens and controls; a theme only changes looks and motion.

Facts are as of 2026-12-01.

## What is live, built and planned

- **Live today (game 0.0.158):** the game uses a flat menu styled by shared design tokens. It has no 3D menu or themes. Theme demos are public on the [review site](https://www.aerobeat-workouts.com/review/).
- **Built, not yet live:** the 3D menu inside the real game on the `menu-integration` branch, with two themes (Frutiger Aqua and Frutiger Aero). This build is the 0.1.0 release candidate, not released as of 2026-12-02. Two more themes, Winter Holidays and New Year's, are built in their own repos but not in any game build yet. On that branch a playlist can carry its own theme, and paid athletes can pick their own theme in Settings. Its review build is at [/review/integration/](https://www.aerobeat-workouts.com/review/integration/).
- **Planned:** four new themes a week from January 2027, built with the **theme kit** (a shared manifest format, checks and reusable parts).

The full technical story, including how to build a theme, is in [Menu themes and the theme kit](../../architecture/themes-and-theme-kit.md).

## Direction

- **Bright, optimistic, glassy.** The first themes follow the "Frutiger Aero" style of the 2000s: clear skies, water, nature and frosted or clear glass.
- **Readable first.** Menu text must meet contrast rules in a browser window and in VR.
- **Fits every screen.** A theme must work from an ultra-wide monitor to a tall phone, and inside a Quest headset.
- **Light enough for a Quest 2.** Each theme has a budget for draw calls, triangles and frame time.
- **Play in the scenery.** Small toys called **verbs** live outside the menu: popping bubbles or ornaments, or drawing in snow. They never get in the way of choosing a song and switch off during gameplay.

## Themes that exist

| Theme | Look |
| :--- | :--- |
| **Frutiger Aqua** (renamed from Helvetica Aqua on 2026-12-01) | A shallow sea under a cumulus sky; playlists are glass spheres; bubbles pop. |
| **Frutiger Aero** | A sunny lagoon shore with a glass tower and waterfall; the menu is frosted-glass panels. |
| **Winter Holidays** | A snowy forest clearing at blue hour; the first theme-kit pilot. Ornaments pop and you can draw in the snow. |

## Other art

- **Gameplay art:** notes, sabers, gloves and walls drawn during Flow and Boxing (repo `aerobeat-asset-gameplay`).
- **Branding:** logo and brand assets (repo `aerobeat-branding`).
- **Avatars, a coach character and cosmetics:** planned ideas only. Nothing is built. See [Locker Room](../meta/locker_room.md).
