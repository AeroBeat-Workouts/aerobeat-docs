# Release Notes

Facts on this page are as of 2026-12-02 (07:30 ET).

## Where release notes live

AeroBeat's release notes will be published as **GitHub Releases** on the game repo, [AeroBeat-Workouts/aerobeat-web-assembly](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/releases). Each release will have a tag (`v<version>`), short player-facing notes, and the static game build attached as its artifact.

**There are no GitHub Releases yet**, and no `v0.1.*` tag. The first release will be **0.1.0**.

## Versions so far

- **0.0.x (up to 0.0.158, live today):** the game at <https://www.aerobeat-workouts.com> was published straight to the website with a simple patch counter. These builds have no GitHub Releases and no formal notes. 0.0.158 stays at the site root until Derrick and the Coordinator promote a newer release to stable.
- **0.1.0 (candidate, not released):** the first semantic version and the first release under the new process. It ships the **menu integration build**: the new 3D menu in front of the real game. The Coordinator approved its contents on 2026-12-01. A candidate branch, `release/0.1.0`, was cut that night and re-cut twice on the morning of 2026-12-02 (latest `523da77`, 07:20 ET), with a pinned list of 18 packages and player notes. It has **not** passed its release gates yet. Its release pages (`/review/latest/` and `/releases/0.1.0/`) are not published; both answer 403. Once released, it will be playable there and listed as a GitHub Release, but the site root will keep serving 0.0.158.

From 0.1.0 on, versions follow `MAJOR.MINOR.PATCH`.

## 0.1.0 draft notes

These are the notes on the candidate branch (`releases/0.1.0/notes.md`), quoted as they stand. They can still change before release.

**What's new**

- A new 3D menu: pick a playlist or song from the home screen and play it, with a results screen when the run ends.
- Two menu themes, Frutiger Aqua and Frutiger Aero. Switch in More → Settings; your choice is remembered.
- Playlist of the day from AeroBeat, plus curated playlists from BeatSaver. Play runs the whole playlist, one song after another.
- Your downloaded songs appear in Library and play from there.
- Control the menu with mouse, touch, your webcam (raise your wrists) or a VR headset.
- In VR, you go from the menu into a song and back without leaving VR.
- Smoother VR play: fewer hitches when notes appear.
- Difficulty now adapts to you automatically.
- Paid athletes can pick their menu theme.
- Sign in on the computer, or in VR with a short code or QR code.

**Known issues**

- VR has been tested on an emulated headset; please report anything odd on a real Quest.
- "Play in this playlist's theme" is remembered per playlist, not once for you.
- The menu still works with the mouse alone; webcam or VR will be required in a later version.
- In 2D, songs still open in their own view rather than inside the menu's scene.
- The first song can take a few seconds to download and prepare.

Note: in the build, only paid and admin athletes can switch themes; guests and free athletes see the picker locked.

How a release is cut, checked and published, and the exact state of 0.1.0, are described in the [Release process](../operations/release-process.md#release-010). What is live today is on the [status page](../architecture/status-2026-11.md).

## Older Godot builds

The earlier Godot prototype published from a different repo, `aerobeat-assembly-community`. That work has stopped; see the [Godot-era archive](../archive/godot-era/README.md).
