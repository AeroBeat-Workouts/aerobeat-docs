# Menu Design

This page describes the AeroBeat menu as Derrick agreed it on 2026-12-01: the screens, what each one shows, how the athlete moves between them, and the rules every screen follows. Every menu, theme and integration Lead builds to it. Facts are as of 2026-12-01.

The design is the target. The menu that runs today is the **menu integration build** on the `menu-integration` branch of `aerobeat-web-assembly`. It covers part of the design. Each section below ends with what that build does today and what is not built yet.

Related pages:

- [Menu Themes and the Theme Kit](themes-and-theme-kit.md): how a theme draws the menu and what a theme must ship.
- [Playlists and curation](playlists-and-curation.md): where the daily playlist, For You and the archive come from.

## Terms

- **Athlete:** the person playing.
- **Guest:** an athlete who has not signed in.
- **Free athlete / paid athlete:** a signed-in athlete on the free tier or on AeroBeat Premium.
- **Theme:** the 3D world the menu and the game sit in, for example frutiger-aqua or frutiger-aero.
- **Personal theme:** the theme a paid athlete picks for themselves in Settings.
- **Playlist theme:** the theme a playlist brings with it.
- **2D:** the flat page on a desktop, laptop or phone, used with a webcam. **VR:** an immersive WebXR session on a headset such as a Quest.
- **Integration build:** the real game with the 3D menu in front of it, built from branch `menu-integration` and published at <https://www.aerobeat-workouts.com/review/integration/>.

## Global rules

These apply to every screen.

1. **One scene.** The menu, gameplay and results all happen in the same theme world, in VR and in 2D. Nothing cuts to a separate screen. The only transition is a fade to black when the theme changes in VR.
2. **Shared gameplay visuals.** Notes, arrows and equipment have the same shapes in every theme. A theme sets only the note colours and the playfield colour.
3. **Crowns mark paid features.** A paid feature is shown, but locked, to guests and free athletes. Hovering over it or aiming at it shows "Part of AeroBeat Premium" and one Upgrade button. There is no other nagging anywhere.
4. **System strip.** Every theme has a fixed, required slot for the system strip: Exit VR (in VR) or Fullscreen (in 2D), Settings, and Account. It is on every menu screen, so there is always a visible way in and out.

## The screens

### 1. Loading and setup

1. A progress indicator shows while assets load.
2. **How are you playing?** Webcam or VR. AeroBeat is a workout, so a webcam or a VR headset is **required** to reach the home screen.
    - Webcam: camera permission, a framing check, then a T-pose.
    - VR: Enter VR, then a T-pose.
    - Neither available: the screen explains what is needed. There is no mouse-only mode. Mouse, touch and keyboard still work as menu pointers alongside the webcam.
3. Calibration happens here, once per session. Starting a playlist never asks the athlete to calibrate again. Recalibrate stays available in Settings and in the pause panel.
4. Returning athletes skip ahead using their last choice.
5. There is no sign-in prompt here.

### 2. Home

- The **Daily playlist** is the hero. It is free, and guests can play it.
- **For You** (Recommended, Popular, New To You), **Library**, and later **Search**. Each shows a crown when it is locked.
- An **Account chip**, always in the same corner.
    - Guest: an eye-catching "Sign in to keep your athlete score".
    - Signed in: the athlete's name and athlete score.
- The system strip.

### 3. Playlist detail

- **Left:** the songs, each song's length, the total time, and a one-line note about the theme.
- **Centre:** the playlist art as a backdrop (not interactive), the **Flow or Boxing** choice (remembered per athlete), and a large **Play** button.
- **Right:** **Your progress**: the athlete's last and best result on this playlist, plus a community line such as "1,240 athletes · 52k punches this week". Friends come later.
- A small **Options** button for modifiers: obstacles off, one-handed, seated. There is no difficulty setting; the athlete score sets the difficulty.
- **Playlist theme toggle** (paid): "Play in this playlist's theme", on or off, with the playlist theme's preview thumbnail. It defaults to on and is remembered per athlete. When it is off, the athlete's personal theme is used.
- Back and Play stay where they are today.

### 4. Gameplay panel

One panel, in the lower left in VR and the same panel in 2D.

- **While playing** it is glanceable only: the playlist's songs, the current song's timeline, level dots, the song score and combo multiplier (top right), and Pause.
- **Visibility:** in VR it is nearly transparent until the athlete looks at it, and it grows when focused with the laser or the wrists. In 2D with a webcam it is semi-transparent until the cursor or a wrist is over it.
- **On pause:**
    - The notes freeze and the world dims with a soft blur.
    - The panel expands to: Resume, Restart song, jump to any song (with a confirm), scrub the timeline, rewind 10 seconds, music and sound volume, Calibrate, and Quit playlist (with a confirm; it goes to Results).
    - In 2D the panel also offers Fullscreen. In VR it offers Recenter and Exit VR.
- Seeking and skipping are available only while paused.
- The athlete score counts only the sections actually played. Results marks a run with skips or rewinds as **partial**.

### 5. Results

- Minutes played, accuracy, the athlete score change (for example +12 → 54) and estimated calories.
- Streak and community totals. Friends come later.
- Play again, and Home.

### 6. Settings

- **Audio:** music and sound effects.
- **Input:** recalibrate, camera or VR setup.
- **Comfort:** seated mode, recenter, reduced motion.
- **Personal theme** picker (crown): a grid of each theme's **preview image**. The personal theme is used on home and the menu screens, and for playlists when the playlist theme toggle is off. Every theme ships a generated preview image as part of the theme kit.
- **Account:** sign in or out, manage subscription, privacy (opt out of play-data capture).
- **Dev mode:** admin and dev accounts only.

### 7. Sign-in and payment from VR

Card entry cannot be drawn inside the 3D world. Stripe requires its own hosted card fields for card security (PCI), and a browser cannot show those inside an immersive WebXR session. So:

- **Sign-in in VR** uses a device code. The world shows "Go to aerobeat-workouts.com/link and enter **K7QM**", with a QR code for phones. The athlete can type the code on any phone or PC; no scanning is needed. The second option, **Open in browser**, leaves immersive mode and opens the login page in a new Quest Browser tab.
- **Payment in VR:** **Open in browser** goes to Stripe Checkout in a new tab. **Send me a link** emails or shows a link and QR code so the athlete can finish on a phone. After payment the account's tier updates, and the game picks it up when the athlete returns.
- **2D (webcam):** the normal login page and Stripe Checkout, in a popup or a redirect.

### Later

A friends system: accounts, friend progress and friend comparisons. It needs its own design and architecture plan before anything is built. See [Friends and social](friends-and-social.md).

## What the integration build does today

As of commit `ad54594` on `menu-integration` (2026-12-01, 20:36 ET). The menu still uses the screens of the shared menu runtime (home, preview, Library, More → Settings, results). The agreed screens above are mostly not laid out yet.

| Design point | Today in the integration build |
| :--- | :--- |
| One scene | **Partly.** In VR one session runs from menu to song to results and back. A second song in the same VR session reuses the gameplay world (`game.hostedAdvance`). In 2D, gameplay still shows the game's own canvas over the menu; the flat hosted mode (`game.playInHosted`) exists on `main` but is not wired in yet. No fade-to-black theme swap in VR: the theme stays as it is until the athlete leaves VR. |
| Shared gameplay visuals | Gameplay visuals come from the game, the same in both themes. Theme note and playfield colours are in the theme kit contract, not yet used by the build. |
| Crowns on paid features | **Partly.** Locked items show a "Premium" label rather than a crown. Picking one says "… is part of AeroBeat Premium." There is no Upgrade button yet. |
| System strip | **Not built.** Settings is under More. Enter VR / Exit VR is a separate pill. There is no Fullscreen control or Account chip. |
| Setup: webcam or VR required, calibration once | **Not built.** The menu opens straight to home and works with mouse and touch alone. Flat play still asks for the webcam T-pose when a song starts. |
| Home: daily hero, For You, Library | **Partly.** The playlist of the day comes from the AeroBeat API when there is a daily, otherwise from a BeatSaver catalog. The three recommendations are BeatSaver playlists. Archive and For You are Library items, locked for guests and free athletes. No Search. |
| Account chip | **Not built.** Sign in and Sign out (with the tier) are in More → Settings. |
| Playlist detail layout (songs left, progress right, Options) | **Not built.** The playlist preview from the menu runtime is used. No Flow or Boxing choice, no community line, no Options. |
| Playlist theme toggle | **Built** as a "Play in this playlist's theme" pill on the preview, paid athletes only, on by default. It is remembered **per playlist**, not per athlete (see Contradictions). |
| Playlist runs | **Built.** Play runs the whole playlist, one song after another, then shows results in the same world. |
| Difficulty | No difficulty UI in the menu. On `main`, the game now picks the difficulty from the athlete score (athlete score slice 3a, commit `5f8faeb`, 2026-12-01). That commit is not yet merged into `menu-integration`. |
| Gameplay panel and pause panel | **Not built.** The game's own HUD shows during play. The game's DOM drawer and transport bar are hidden in the integration build. A "Menu" button ends the run. |
| Results | **Partly.** Song or playlist name, "N of M songs", score, hits and misses. Buttons: Play again and Test. No minutes, accuracy, athlete score change, calories or streak. |
| Settings: personal theme picker | **Built** in More → Settings for paid and admin athletes, listing the bundled themes (frutiger-aqua, frutiger-aero), locked for others. 640×360 preview images ship with the build. |
| Settings: privacy | **Built** for signed-in athletes: "Share my play data" and "Show my country" (community totals), both working against the real API. |
| Settings: audio, input, comfort, dev mode | **Not built** in the menu. |
| Sign-in in 2D | **Built:** the Cognito hosted sign-in page. It completes only on registered pages (`/review/integration/` and localhost) until the sign-in provider can carry a return path. |
| Sign-in in VR (device code) | **Built** ahead of plan: code plus a locally drawn QR code, polling, and Open in browser. The QR is small because it sits in the theme's hero art slot. |
| Payment | **Not built.** No Upgrade, Stripe Checkout or "Send me a link" in the menu. The email-link endpoint was planned to land on 2026-12-02. |

The integration build's own end-to-end journeys are listed in the `aerobeat-web-assembly-menu-integration` README. As of the evening of 2026-12-01 they included home, flat-play, flat-test, touch, settings-theme, library, vr, webcam, advance, controls, auth and vr-signin.

## Contradictions and open points

- **Playlist theme toggle memory.** The design says "remembered per athlete". The build stores the choice per playlist (`aerobeat.playInPlaylistTheme`). One of them needs to change.
- **Sign-in timing.** The integration plan says device-code sign-in comes after 0.1.0. It was built early (commit `2cabfc4`) and is on the branch that 0.1.0 is cut from.
- **Mouse-only access.** The design requires a webcam or VR to reach home. The integration build, and the current E2E journeys for mouse and touch, reach home without either. The setup gate is slated for after 0.1.0.

## Sources

- aerobeat-web-assembly/.plans/2026-12-01-menu-design.md (agreed with Derrick, 2026-12-01)
- aerobeat-web-assembly-menu-integration/.plans/2026-12-01-menu-integration.md
- aerobeat-web-assembly-menu-integration/README.md
- aerobeat-web-assembly-menu-integration/src/integration/app.js
- aerobeat-web-assembly/.plans/2026-12-01-theme-kit.md
- Git log of `aerobeat-web-assembly` and `menu-integration`, 2026-12-01 14:00–20:40 ET
