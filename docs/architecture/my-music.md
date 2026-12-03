# My Music

My Music lets a paid athlete keep a private song library, make personal playlists and
share those playlists with accepted friends. Songs can come from an audio file or a
YouTube link. A free friend can play a shared playlist without uploading another copy
or buying Premium.

This page describes the service implemented as of **2026-12-02**, including the actual-size
YouTube check (`9c62e73`) and failed-map retry (`c21a77f`). The
[My Music API contract](generated-chart-service-api.md#my-music) owns request bodies,
responses and error codes; this page explains how the pieces fit together.

## Delivery status

- **Server implemented:** private audio storage, uploads, YouTube fetching, chart generation,
  personal playlists, friend sharing, limits, removal and retry.
- **API deployment evidence:** the owning My Music plan records a live 34/34 API journey
  after the size-cap fix, and another 34/34 run against the age-correction deployment.
  Those runs cover upload, generation, owner playback access, free-friend access and revocation.
  The over-cap YouTube cases have source regression tests, not a recorded live over-cap trial.
- **Game integration is separate:** the menu-integration source includes My Music and has
  local game-flow evidence. The owning plan still has published-review game acceptance
  pending. This page does not claim that the stable public game ships that UI.

## Adding a song: the athlete's flow

1. **Sign in and open My Music in Library.** The integration design puts the paid library
   and personal playlists here; free athletes get Shared with me and locked paid controls.
   Adding files is a browser action. The VR design directs athletes to add songs from a
   browser, then play them on the headset.
2. **Confirm the rights promise.** There is an account-level acceptance timestamp and an
   explicit “I have the rights to upload this” confirmation for each song. The service
   requires the per-song confirmation and records its time. The account-creation UI's
   use of the separate account-level promise still needs verification; the timestamp
   alone is not a substitute for the per-song check.
3. **Choose a file or paste a YouTube link.** Supply a title and artist if desired. The
   library shows fetching or generating while work is pending, then ready or failed.
4. **Wait for the maps, then play.** The service creates the charts. The game obtains the
   private audio and chart bundle, verifies the audio, applies the manifest's edits and
   assembles the playable package. See [chart assembly](generated-chart-service-api.md#what-the-service-stores).
5. **Make a playlist and choose friends to share it with.** Sharing is not a public song
   catalogue. Only accepted friends on that playlist's share list can use the owner's copy.

Every new library song counts toward the daily new-song allowance, even when another
athlete has already generated charts for the same file. Replaying a song or retrying
failed map generation does not spend another pick. Read the current allowance and
library limits from the service, not from constants in the game.

## File upload: the developer's flow

The browser computes the file's SHA-256 hash and exact byte count. It asks the service
for a short-lived upload URL with that hash, size, extension and rights confirmation.
Supported extensions are MP3, M4A, OGG, FLAC, WAV and WebM.

The browser sends the raw bytes directly to private storage using the returned headers.
The signed URL is limited to the declared size and lasts one hour. After the upload,
the browser tells the service it is complete. Completion checks the actual byte count,
hash and recognised audio signature before chart generation. A mismatch deletes the
bad upload rather than leaving an unplayable song. An unfinished upload reserves space
and a song slot for at most an hour; a later library refresh clears expired uploads.

Poll the library while songs are pending. Reading the library refreshes generation
results and relayed YouTube requests; do not assume that a successful upload means the
maps are ready. The [contract](generated-chart-service-api.md#my-music) documents the
upload sequence and the returned song states.

## YouTube: check the fetched bytes, not the link

The server accepts a link and asks the home-network relay to fetch its audio. Once the
bytes arrive, the service hashes them and stores them like a file upload. The permanent
song identity is **`upload:<sha256>`**, not the YouTube video id. The original video id
and `source: "youtube"` remain on the song for display and removal handling.

A link has no known byte count at admission. The service therefore checks the **actual
fetched size** before keeping a private copy:

- The audio must fit the single-file cap.
- Existing library bytes plus the fetched audio must fit the athlete's storage cap.
- If either check fails, the link remains visible as **failed**, with a reason. No private
  copy, generator pointer or generation job is created. It consumes neither a song slot
  nor a new-song pick.
- A pending fetch does reserve a song slot. A failed link does not. Remove a failed link
  before adding that same link again; it is not a failed chart job that the map-retry
  action can repair.
- If the exact audio is already in this athlete's library, the pending link resolves to
  that existing song without storing or charging a second copy.

YouTube requests also have an hourly rate limit. A link accepted for fetching is not a
promise that the video is available or that the resulting audio will fit.

## Storage and limits

My Music is an exception to the older chart service's transient-audio model. Its private
library audio is retained for later playback, not discarded after generation or subject
to the older YouTube delivery path's 24-hour expiry.

Each athlete has a separate private audio copy under the library-audio storage prefix.
Charts are cached by file hash and can be reused between athletes with identical files.
The generator's upload metadata points to an existing copy; removing one athlete's song
does not remove another athlete's private copy. There is no extra staging-audio copy in
the current implementation.

Default paid limits are **500 songs, 3 GiB of audio, 50 playlists, 100 songs per playlist
and 25 sharing friends per playlist**. One file is limited to **64 MiB**. These are binary
byte counts (`3 × 1024³` and `64 × 1024²`); the API contract labels them GB and MB.
The free tier cannot add songs or create playlists, but can receive shares. Admin
limits and exact setting names are in the [contract's limits table](generated-chart-service-api.md#my-music).

All limits are server settings. Non-number values fall back to the defaults rather than
silently becoming zero (`3a94758`). The library response supplies current limits and
usage in songs and bytes. Show those values to the athlete and explain whether a refusal
means library space, song count, the daily allowance or the hourly YouTube allowance.
Removing a song frees storage; it is not a refund of today's pick.

## Failed maps: Try again is not another upload

When chart generation fails but the stored audio still exists, the athlete can choose
**Try again**. The service rewrites the generator pointer and resubmits that same song,
returning it to generating (or ready if already cached). The existing pick is reused.
A retry on a song that is not failed simply returns its current state.

If the private file is missing, retry returns `audio_unavailable`: remove the song and
add the file again. A failed YouTube fetch has no stored song hash to retry, so remove
that link and add it again after addressing its error. Keep these two recovery actions
separate in the UI instead of offering a retry button that cannot work.

## Playlists, access and removal

A personal playlist can contain the owner's uploaded songs and other songs they have
already picked. Updating its share list replaces the previous list. Each newly added
friend receives an inbox message; this is not an SMS delivery promise.

The free friend reads Shared with me, downloads the chart bundle and plays the owner's
private audio. The audio API can return a one-hour signed URL as JSON; the browser can
then fetch that URL directly, without forwarding the API sign-in header to storage.
The normal chart assembly and hash checks still apply.

The service rechecks the friendship and share when serving a shared playlist or issuing
an audio URL. Unsharing, deleting the playlist or ending the friendship removes that
access. A URL already issued is short-lived; revocation is not a promise to erase bytes
already downloaded. Removing a song deletes the owner's file and removes it from their
personal playlists.

As of December 3, copyright removal restricts retained content and quarantines private
audio, removing the former serving key so old signed URLs cannot fetch it. The same
file cannot be re-uploaded while its takedown is active. After a complete valid
counter-notice and the required waiting period, restoration returns the same retained
content without reupload or chart regeneration, unless another hold applies. Historical
audio deleted under the older implementation cannot be recovered by this change.
Allegations are not confirmed strikes. Three active human-confirmed infringements in
365 days block uploads; account termination is a separate reviewed decision. See the
[copyright notice contract](generated-chart-service-api.md#admin-copyright-notices-dmca)
and the [inbox contract](generated-chart-service-api.md#inbox), rather than treating
these states as generic generation failures.

## Sources and verification limits

Read against the service README, `src/domain/music.js`, `src/api/handler.js` and
`test/music.test.js` at service head `4456f95`. Relevant changes since 2026-12-02
07:30 US Eastern:

- `e24f069`: My Music storage, uploads, playlists, sharing and copyright hooks.
- `88241a7`: keep removed rows even for unfinished uploads.
- `3a94758`: non-number limit settings fall back to defaults.
- `c21a77f`: retry failed map generation without another daily pick.
- `f52de25`: README feature summary.
- `9c62e73`: actual-size checks for relayed YouTube audio.

The API contract already carries the owner's My Music updates `e9bfa9b` and `943b549`.
The delivery status above uses the RESUME section of the My Music plan in the
`aerobeat-web-assembly-menu-integration` checkout. Its current notes supersede the
plan's older staging-copy description. No product tests or live account actions were
performed for this documentation pass; published game acceptance remains with the
owning integration and release lanes.
