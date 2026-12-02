# Release Process

This page explains how an AeroBeat game build reaches the public site, how to check it and how to roll it back. Facts are as of 2026-12-01.

There are two processes right now:

- **Today (0.0.x):** a signed build is copied to the site by one deploy script. The live game at the site root is **0.0.158**. This is what actually runs, and what you use in an emergency.
- **New process (from 0.1.0):** Derrick approved a release process on 2026-12-01. It adds semantic versions, candidate branches, fixed freezes, staging, a human gate and immutable kept releases. Its first slice of tooling landed on `aerobeat-web-assembly` `main` on the evening of 2026-12-01 (see [Release tooling status](#release-tooling-status)). **No release has been published with it yet.** The first, 0.1.0, is described in [The 0.1.0 proposal](#the-010-proposal).

Both are described below. Read [Verification Standard](verification-standard.md) first if you are about to ship anything. It sets the end-to-end test and golden rules that every release gate depends on.

## Terms used on this page

- **Assembly:** the repo `aerobeat-web-assembly`. It composes the game from sibling packages (`aerobeat-web-renderer`, `aerobeat-web-gameplay` and others) and builds the page the athlete opens.
- **Linked sibling:** a package the assembly depends on with a `file:../aerobeat-web-*` link in `package.json`. There are 14. The build uses whatever is checked out in each sibling folder, so their state matters.
- **Signed build:** the output of `npm run build:friend-game`. A script records the SHA-256 of every file and the commit of every linked sibling in `friend-game-bundle-manifest.json`.
- **Build stamp:** a string like `FRIEND-GAME-CPU-0.0.158-11cd43dc63635640d7453ea4`. It is the package version plus a hash of all source commits. It is compiled into the entry script, so you can read it from the live site.
- **Frozen snapshot:** a copy of a signed build kept under `aerobeat-web-assembly/.tmp/cpu-r<NNN>-verified-<commit>/`. Snapshots are never edited. They are what gets deployed and what you roll back to.
- **Release fingerprint:** a SHA-256 over the assembly's sources plus the exact commit and tree of each pinned sibling. It is computed by `scripts/release-fingerprint.js`.
- **Tuple:** the file `releases/<version>/tuple.json` that pins every repo's commit and version for one release. Written by `scripts/release/tuple.js`.
- **Released vs stable:** a *released* version is published to `/review/latest/`, `/releases/<version>/` and a GitHub Release. The *stable* version is the one at the site root. They are separate decisions (see Decision 12 below).
- **CDN:** Amazon CloudFront, which serves the site from S3 storage.

## Where the game is hosted

- **Live site:** <https://www.aerobeat-workouts.com>. The bare domain redirects to `www`.
- **Storage:** a private S3 bucket named `aerobeat-site-<AWS account>`. Only CloudFront may read it.
- **CDN:** one CloudFront distribution whose comment is `aerobeat-site`. It also serves `/legal/` and `/review/`.
- **Credentials:** the AWS CLI profile `aerobeat` on the agent machine **pico**. All resources are tagged `project=aerobeat`. See [Security](../architecture/security.md) for what that profile may change.
- **Owner of the site infrastructure:** the bsgen/API Lead. The deploy script lives in `aerobeat-website/ops/deploy.sh`.

The site root is the game build. `/legal/` holds the privacy policy and terms from `aerobeat-website/legal/`. `/review/` holds review pages; the game deploy never touches it.

Before 2026-11-30 the public link was a Tailscale Funnel on pico, served by systemd user units (for example `aerobeat-r153-abprobe` on loopback port 4216) running `scripts/serve-friend-game.js`. Old README sections and plans still describe that path. As of 2026-12-01 the public game is the S3 and CloudFront site.

To find the distribution ID when you need it:

```bash
aws --profile aerobeat cloudfront list-distributions \
  --query "DistributionList.Items[?Comment=='aerobeat-site'].Id | [0]" --output text
```

## How a 0.0.x release ships today

This is the path that produced 0.0.158. Run it from `~/.dsh/projects/aerobeat/aerobeat-web-assembly` on `main` unless a step says otherwise.

**Note (2026-12-01 evening):** the release tooling merge changed `main`. Its version is now `0.1.0`, and `npm run version:patch` and the `aerobeat-release-proof` meta tag are gone. Step 1 below therefore only works on a commit from before that merge, such as the 0.0.158 release commit. Use this section to understand or redeploy the kept 0.0.x snapshots, not to cut a new 0.0.x release.

### 1. Set the version

```bash
npm run version:patch
```

This bumps `package.json`, `package-lock.json` and the `aerobeat-release-proof` meta tag in `index.html`. Then change the exact version literal in `scripts/validate-shared-hash-provenance.js` (the line `assert.equal(packageJson.version, "0.0.158", ...)`). That test fails on purpose until the literal matches. Commit both changes.

### 2. Make every sibling clean and pushed

The signing step refuses a dirty sibling. The fingerprint check also requires each pinned sibling to sit exactly on its pinned commit, and on `origin/main`. Commit and push sibling work first.

### 3. Run the source checks

```bash
npm run check        # JSDoc types, import boundaries, component rules, console noise, CV doc coherence
npm test             # check + test:unit (about fifty validators, including the fingerprint check)
npm run test:browser # long Chromium suite; run when the change touches rendering or play
```

### 4. Build and sign

```bash
npm run build:friend-game
```

This builds into `dist-friend-game/` and then runs `scripts/write-friend-game-bundle-manifest.js`. It fails if any of the 15 repos (assembly plus 14 siblings) is dirty, if any expected asset is missing, or if diagnostic pages, source maps or GPU experiments slipped in. It prints `Signed <N> files in dist-friend-game` (59 files for recent releases).

### 5. Run the focused checks on the signed build

Run the end-to-end checks for what changed, against `dist-friend-game`. Examples from recent releases:

```bash
npm run test:bomb-core          # 0.0.158
npm run test:disk-recording     # 0.0.157
npm run test:movement-replay    # signed Download Data -> Test replay
```

### 6. Freeze the snapshot

Copy the signed build to its permanent name and never touch it again. The naming used so far is `cpu-r<patch>-verified-<short commit>`:

```bash
cp -a dist-friend-game .tmp/cpu-r158-verified-4ac9ba3
```

### 7. Publish and invalidate the CDN

Derrick approves each public publication. Then, from `~/.dsh/projects/aerobeat/aerobeat-website`:

```bash
AWS_PROFILE=aerobeat ops/deploy.sh ../aerobeat-web-assembly/.tmp/cpu-r158-verified-4ac9ba3
```

The script is safe to rerun. It:

1. Copies the build plus `legal/` into a temporary folder.
2. Syncs `assets/` to S3 with one-year immutable caching, and everything else with `no-cache`. Both syncs use `--delete`. The root sync excludes `review/*` and, since 2026-12-01, `releases/*`.
3. Fixes content types for `.wasm`, `.task` and `.glb` files.
4. Ensures the certificate, CloudFront distribution, security-header policies and the `www` redirect exist.
5. **Invalidates the CDN** with `create-invalidation --paths "/*"` on the existing distribution.
6. Sets the bucket policy and DNS records.

If you only need to clear the cache (for example after a manual fix), run the invalidation alone:

```bash
aws --profile aerobeat cloudfront create-invalidation --distribution-id <distribution-id> --paths "/*"
```

### 8. Check what is live

Confirm the live entry script carries the expected build stamp:

```bash
ENTRY=$(curl -s https://www.aerobeat-workouts.com/ | grep -o 'assets/index-[^"]*\.js' | head -1)
curl -s "https://www.aerobeat-workouts.com/$ENTRY" | grep -o -m1 'FRIEND-GAME-CPU-[0-9.]*-[0-9a-f]*'
```

On 2026-12-01 this printed `FRIEND-GAME-CPU-0.0.158-11cd43dc63635640d7453ea4`. Past releases also compared the SHA-256 of the live HTML and entry script with the frozen snapshot files.

**Do not trust the `aerobeat-release-proof` meta tag.** On 2026-12-01 the live HTML said `0.0.153` while the game was 0.0.158. The build stamp is the reliable version. The new process removes that tag.

### Rollback today

Redeploy the previous frozen snapshot with the same command:

```bash
AWS_PROFILE=aerobeat ops/deploy.sh ../aerobeat-web-assembly/.tmp/cpu-r157-verified-1b3596c
```

The previous release is only as safe as its snapshot folder. Do not delete `.tmp/cpu-r*-verified-*` folders. Because `deploy.sh` syncs with `--delete`, the old release's hashed assets are removed from S3 at each deploy; the snapshot on pico is the only copy. A second copy of 0.0.158 is kept at `/releases/0.0.158/` on the site (see [Rollback](#rollback)).

## The release fingerprint check

`scripts/release-fingerprint.js` pins 10 siblings by commit and tree: web-hash, web-vendor-beatsaver, web-content-authoring, web-content, web-audio, web-contracts, web-renderer, web-gameplay, web-input and web-ui. It hashes `index.html`, `package-lock.json`, `vite.config.js` and the `src/` and `assets/` folders of the assembly and of every linked package. It throws if a pinned sibling is on another commit or has uncommitted changes (one exception: an unstaged `.beads/interactions.jsonl`).

Run the full check, which is also part of `npm test`:

```bash
node scripts/validate-shared-hash-provenance.js
```

It also checks that each pinned commit equals the sibling's `origin/main` and public `main`, and that the version literal matches `package.json`.

Print just the fingerprint:

```bash
node --input-type=module -e "const m = await import('./scripts/release-fingerprint.js'); console.log(m.computeReleaseFingerprint())"
```

If it fails with `Release dependency provenance drifted for <package>`, the sibling moved past its pin. Either check out the pinned commit in that sibling (only if you own that work), or update the pin to the new commit and tree:

```bash
git -C ../aerobeat-web-content-authoring rev-parse HEAD HEAD^{tree}
```

Earlier on 2026-12-01 the check failed in the canonical checkout because `aerobeat-web-content-authoring` had moved past its pin. The release tooling adds `tuple.js pin`, which re-pins this file to a release's tuple; `main` was re-pinned with it that evening.

### The older raw release proof

`npm run build-release` (`scripts/build-release.js`) writes an unminified build to `release/raw/<version>/` with `aerobeat-release-proof.json`. The target folder is claimed once and never overwritten. Set the base path explicitly:

```bash
AEROBEAT_BASE_PATH=/ npm run build-release
```

This path was used up to raw `0.0.70`. Later public releases used the signed build above. `npm run submit-release-to-github` only wrote a dry-run JSON for version `0.0.1`; it never created a GitHub Release, and the release tooling removed it on 2026-12-01. As of 2026-12-01 the assembly repo has no GitHub Releases.

## Review pages (staging today)

Review pages are published separately under `/review/`, which the game deploy leaves alone. Both scripts sync to S3 and then invalidate only their own paths.

| What | Script (in `aerobeat-web-assembly`) | URL | Invalidated path |
| :--- | :--- | :--- | :--- |
| Theme demos, VR visual test, VR menu handoff | `design/publish-review.sh` | <https://www.aerobeat-workouts.com/review/> | `/review/*` |
| Menu integration build (branch `menu-integration`) | `scripts/build-integration-review.sh`, then `design/publish-integration.sh` | <https://www.aerobeat-workouts.com/review/integration/> | `/review/integration/*` |

The menu integration scripts exist only on the `menu-integration` branch. Read them in the separate checkout `aerobeat-web-assembly-menu-integration`.

## The new release process (policy from 0.1.0)

Derrick approved these rules on 2026-12-01. They are current policy. Decisions 8–12 were added later the same day (about 16:52 ET) and change parts of the original draft; where they differ, they win. The tooling is described in [Release tooling status](#release-tooling-status).

### Versions

- The **product version** is semantic: `MAJOR.MINOR.PATCH`. The first release under this process is **0.1.0**. The `0.0.x` counter is retired.
- **Minor** bumps are for new features and visible changes, such as the new menu and themes, VR play, tiers or athlete score. They are frequent for now. **The Coordinator decides when to bump the minor version** (Decision 9).
- **Patch** bumps are for fixes only.
- **Major** (1.0) is the public launch. That is Derrick's call.
- Each **sibling package** keeps its own semver. Its owning Lead bumps it when its bytes change.
- The **release record** pins every package's exact commit and version: `scripts/release-fingerprint.js` plus the tuple file. The release notes list them.

### Branches

- There are no long-lived release branches. Work lands on topic branches.
- One **Release Lead** owns a candidate branch, `release/<version>`. Topic branches fast-forward into it. No merge commits.
- At freeze, `main` of each repo fast-forwards to the frozen tuple.
- `menu-integration` becomes `main` through such a candidate, but only after Derrick approves the switch.

### Freezes and candidates

- Freezes happen at **fixed times**. Proposed: 06:00, 14:00 and 22:00 ET, as in the Apex project. Derrick has not yet confirmed the times.
- **Candidates are built ahead of each freeze** (Decision 8). A candidate holds only proven work: its regression E2E passes, and every feature or bug fix in it passes its own E2E. Anything unfinished, unproven or untested moves to the next patch window.
- If a candidate fails a gate, the release slips to the next freeze. It is not patched in place.
- A release may be delayed, or two releases combined, when a prioritised fix needs it.

### Released is not stable

Decision 12 splits publishing into two separate decisions:

- **Released.** Releases (minor and patch) ship on schedule to `/review/latest/`, to an immutable copy at `/releases/<version>/`, and as a GitHub Release. Anyone can play a released version at those paths.
- **Stable.** The version at the site root, <https://www.aerobeat-workouts.com/>, is the **stable** game. Derrick and the Coordinator decide together when a release becomes stable. It never happens automatically.

Releasing a version does not change the stable home-page version.

### Gates, in order

1. **Source tests.** Each Lead's focused tests and repo checks (`npm run check`, `npm run test:unit`).
2. **Candidate build.** The Release Lead builds the candidate and runs every repo gate plus the release fingerprint check.
3. **Local E2E and goldens.** The full journeys run against the candidate build: menu, flat Play and Test, emulated VR, webcam with a fake camera, playlists from the API. Screenshots are compared with accepted goldens at 5% by default.
4. **Staging publish and public E2E.** The candidate is published under `/review/release/<version>/` on the same site. The same E2E runs against the public URL with the real API. AeroBeat is open source, so public access is fine.
5. **Release.** On schedule, the candidate is published to `/review/latest/`, `/releases/<version>/` and the GitHub Release, through the publish script, never by manual upload. A public E2E then runs on `/review/latest/`, and the version shown in the game must match.
6. **Stable (separate).** Derrick plays the release on Quest and desktop and approves. Only then is it promoted to the site root, followed by a public E2E there.

Three further rules feed the gates:

- Every feature or bug fix comes with one or more E2E tests on real AeroBeat. They run before the change reaches `main` and again in the release checks.
- **Regression fixtures:** a common set of songs, maps, difficulties and modes is used in every release check.
- **Performance** checks are release gates: frame time on emulated Quest 2, load time and memory.

### Release notes, tags and the GitHub Release

- **GitHub Release notes are brief, non-developer bullets** (Decision 10): what changed ("What's new") and known issues. Component versions are added from the tuple in a collapsed block.
- The tag `v<version>` goes on the release commit. Beads are closed.
- Each release is also a **GitHub Release** on `aerobeat-web-assembly`. Its artifact is the static game build, so a future installer can consume it.
- `aerobeat-workouts.com` keeps opening straight into the game. Website pages such as the policies sit beside it.

### Rollback

- A published release is never overwritten. Each release's build is kept as an immutable copy at `/releases/<version>/`.
- Fixes ship as the next patch.
- Rollback means promoting an older kept release to the site root again. That takes minutes.
- `/releases/0.0.158/` holds a copy of the live root taken on 2026-12-01 at 17:07 ET. It is the rollback target for the first stable promotion. It uses absolute `/assets/` paths, so it only works once promoted to the root. Releases from 0.1.0 on use relative paths and also play in place under `/releases/<version>/`.
- Since `aerobeat-website` commit `64f5851` (2026-12-01), `ops/deploy.sh` keeps `/releases/*` on root syncs, so a root deploy no longer deletes kept releases.

### Roles

- **Release Lead** (a Task Lead): owns the candidate, the gates and publishing. Also lists release contents for the ticket board.
- **Feature Leads:** own their source tests, the E2E for their change, and their packages' versions.
- **Coordinator:** schedules freezes, decides minor bumps, runs the human gate with Derrick, and decides stable promotion with Derrick.
- **bsgen/API Lead:** owns the site's S3 and CloudFront setup, security headers and `ops/deploy.sh`.
- **Ticket board Lead:** runs the ticket board (below).

## Release tooling status

As of the evening of 2026-12-01, the first slice of tooling is merged into `aerobeat-web-assembly` `main`. Plan: `.plans/2026-12-01-release-tooling.md`, epic Bead `aerobeat-web-assembly-otnf`, owned by the Release Lead (session-4c3a4f76). It has been run locally but has not yet published a release.

| Piece | File | State on `main` |
| :--- | :--- | :--- |
| Version scheme | `scripts/release/version.js` | **Landed.** `package.json` is `0.1.0`. `version:patch` and the stale meta tag are gone. The build writes `version.json`. Bump with `node scripts/release/version.js bump minor\|patch`. |
| Candidate and tuple | `scripts/release/tuple.js`, `releases/<version>/tuple.json` | **Landed.** `candidate`, `write`, `pin` (re-pins `release-fingerprint.js` to the tuple), `verify` and `freeze`. Dry run unless `--apply`. No 0.1.0 tuple is committed yet. |
| Regression fixtures | `releases/fixtures.json` | **Landed.** BeatSaver maps pinned by version hash. The short and long maps were replaced with `238a` and `16894` because the first choices were not in the AeroBeat API package cache. |
| Gates | `scripts/release/gates.mjs --version=<v> [--url=<deployed>]` | **Landed.** Repo checks, build, E2E suites on the fixtures (including the athlete score adaptive and struggle journeys), golden diffs at 5%, performance. Report under `.tmp/release-gates/<v>/`. |
| Performance | `scripts/release/perf-release.mjs`, `releases/perf-baseline.json` | **Landed.** The 0.1.0 baseline was recorded on 2026-12-01 with software rendering. The real gate is "no more than 20% worse than the last release". The absolute ceilings are generous (frame p95 250 ms) because a headless software renderer is not a Quest. |
| Publish | `scripts/release/publish.sh` | **Landed.** Subcommands `stage` (to `/review/release/<v>/`), `release` (`/review/latest/` + `/releases/<v>/` + GitHub Release), `verify`, `promote-stable` (needs `--stable-approved`) and `verify-stable`. Rollback is `promote-stable` of an older version. Dry run unless `--apply`. |
| Release notes | `releases/0.1.0/notes.md`, `scripts/release/notes.js` | **Draft** for 0.1.0 (player-facing). |
| Freeze checklist | `docs/release-checklist.md` | **Landed.** Summarised below. |

A local rehearsal on the `menu-integration` branch passed the build, fixtures, API playlist, API song, VR visual test and playlist review gates. The integration E2E passed 89 of 90 steps; the failures were in playlist advance and page load under machine load.

### Freeze checklist

1. **Cut the candidate.** `tuple.js candidate --version=<v> --from=<ref> --apply` creates `release/<v>`. Proven topic branches fast-forward into it. List the release's Beads under `candidates` in the ticket board ledger.
2. **Pin the tuple.** `tuple.js write`, then `tuple.js pin --apply`, commit both, then `tuple.js verify`. Every sibling repo must be clean and at its pinned commit.
3. **Write the notes.** `releases/<v>/notes.md`: short player bullets under "What's new" and "Known issues". Bugs labelled `known-issue` go under Known issues.
4. **Local gates.** `gates.mjs --version=<v>`. Every required gate must pass, or the release slips.
5. **Stage.** `publish.sh stage <v> --apply`, then the public gates against `/review/release/<v>/`.
6. **Release (on schedule).** `publish.sh release <v> --apply`, then `publish.sh verify <v> --apply`.
7. **Freeze mains.** `tuple.js freeze --apply` fast-forwards each repo's `main` and tags the assembly. Close the release Beads and move them from `candidates` to `released` in the ledger.

Stable is separate: after Derrick approves, `publish.sh promote-stable <v> --apply --stable-approved`, then `publish.sh verify-stable <v> --apply`.

### Open dependencies

- The root page's content security policy must match the `/review/` policy the build is tested under, before any stable promotion.
- Sign-in on release paths: the hosted sign-in page can only return to registered pages. Release paths need the sign-in provider to carry a return path.

## The 0.1.0 proposal

**Status: PROPOSED (2026-12-01).** Owner: the Release Lead (session-4c3a4f76). Source: `aerobeat-web-assembly/.plans/2026-12-01-release-0.1.0-proposal.md`. It needs Derrick's approval before the candidate is cut. See [Contradictions](#contradictions-found-on-2026-12-01) for a later note that says the Coordinator approved it.

0.1.0 is the first release under the new process. It is the **menu integration build**: the shared 3D menu in front of the real game. It targets:

- `/review/latest/`,
- `/releases/0.1.0/` (immutable),
- a GitHub Release `v0.1.0` on `aerobeat-web-assembly`.

**The site root keeps serving today's game (0.0.15x)** until Derrick and the Coordinator choose to promote 0.1.0 to stable.

Proposed contents:

1. **New menu front door** (branch `menu-integration`): home with playlists and recommendations, previews, Library, More → Settings. Mouse, touch, webcam wrists and VR. One VR session from menu to song and back. See [Menu Design](../architecture/menu-design.md) for what the menu does today.
2. **API playlists:** the playlist of the day from the AeroBeat API, API song packages for entitled athletes, BeatSaver fallback for guests.
3. **Playlist runs:** Play runs the whole playlist, with a results screen after each run.
4. **VR fixes** already on the renderer and gameplay `main`: hosted VR play inside the menu scene, spawn-hitch prewarm, camera-free Play in VR, Boxing in VR without knee strikes.
5. **Both themes:** frutiger-aqua (renamed from helvetica-aqua) and frutiger-aero 0.3.0, at their pinned release commits.

Not in 0.1.0 (next minor), unless their Leads land and prove them before the freeze: athlete score and difficulty controller UI, the theme kit, the gameplay HUD proposal, the winter-holidays theme, and the boxing map research outcomes.

What has to happen first:

- `menu-integration` slice 2 finishes and is proven, with its E2E green on the built page.
- The theme rename (helvetica-aqua → frutiger-aqua) is in the integration build's dependencies and pins.
- Derrick accepts the integration goldens at the human gate. They are still candidates.

Decisions the proposal asks for:

1. Approve the contents (or add or remove items).
2. Approve the freeze times 06:00 / 14:00 / 22:00 ET, and which freeze 0.1.0 targets.
3. Keep a copy of today's live root as `/releases/0.0.158/` as a rollback target. Recommended: yes. (The copy has since been made.)
4. Later and separately: when to promote 0.1.0 to stable.

## Ticket board

AeroBeat has no Jira. Work and known bugs are shown on a kanban board in **GitHub Projects** on the AeroBeat-Workouts org, over the Beads (Decision 11). Plan: `aerobeat-web-assembly/.plans/2026-12-01-ticket-board.md`, Bead `aerobeat-web-assembly-iyy8`. Owner: the ticket board Task Lead (session-1514811d).

- **Board:** the org project "AeroBeat", <https://github.com/orgs/AeroBeat-Workouts/projects/1>, visible to org members.
- **Beads stay the source of truth.** Each card is a GitHub issue in the owning repo, and its title ends with the Bead ID. The Bead's `external_ref` points back at the issue. **Change the Bead, not the issue:** the hourly sync overwrites issue edits.
- **Columns:** Backlog, Ready, In progress, In review/QA, Release candidate, Done.
- **Fields:** Release, Area, Ticket type (feature or bug; GitHub reserves "Type"), Owner Lead, Bead, plus GitHub's built-in Repository.
- **A ticket is Done only when it shipped in a live release that passed its E2E.** "Live release" means released to `/review/latest/` and `/releases/<version>/` with a GitHub Release; it does not have to be stable. Merged code, or a closed Bead, sits in In review/QA until a release lists it.
- **Releases drive the last two columns.** The Release Lead edits `aerobeat-web-assembly/scripts/ticket-board/releases.json`: `candidates` (version → Bead IDs, the Release candidate column), `released` (the Done column, issue closed) and `stable` (version → promotion date, a badge only).
- **Known bugs:** filter the board by `"Ticket type":bug`. Bugs labelled `known-issue` go in the release notes.
- **Sync:** `scripts/ticket-board/run-hourly.sh` runs `sync.py` once an hour from the ticket board Lead's session timer (pico has no cron).
- **First sync (2026-12-01):** 249 cards across 6 repos (Ready 102, In progress 83, In review/QA 44, Backlog 20; 63 bugs). A second run made no changes. Archived repos are skipped. The theme repos, `aerobeat-web-api` and the bsgen service repos have no Beads yet, so they have no cards.

## Contradictions found on 2026-12-01

These are differences between the source plans and the code as of 20:40 ET. They are listed so the owners can settle them; this page follows the newest decision where one is clear.

- **0.1.0 status.** The proposal file says PROPOSED. The release tooling plan's 19:58 checkpoint says the Coordinator approved 0.1.0: `menu-integration` as of its 21:30 commit (proven work only), freeze at 22:00 ET, release to `/review/latest/`, `/releases/0.1.0/` and GitHub, and no stable promotion. The proposal file has not been updated to match.
- **Root promotion in the original draft.** The draft gates (step 6, "promote staging to the live site at the root") conflict with Decision 12. This page follows Decision 12: releasing does not touch the root.
- **Fixed freezes.** The draft said "no fixed daily schedule yet"; Decision 3 says fixed times. The times are still marked proposed.
- **Sign-in in 0.1.0.** The draft notes (`releases/0.1.0/notes.md`) say "Sign-in is not in this version yet". The `menu-integration` branch, which 0.1.0 is cut from, now has sign-in in 2D and device-code sign-in in VR.
- **Adaptive difficulty.** The proposal lists the athlete score and difficulty controller as *not* in 0.1.0. The notes (commit `5e6c14c`) say "Difficulty now adapts to you automatically". The adaptive difficulty commit (`5f8faeb`) is on `main` but not yet merged into `menu-integration`.
- **Theme switching in the notes.** The notes say anyone can switch themes in Settings. The build locks the theme picker for guests and free athletes.
- **API playlists "in progress".** The proposal calls them in progress; the menu integration plan records them done and published (94/94 E2E on the published build).
- **Stage target.** The release tooling plan says `stage` publishes to `/review/release/<v>/` **and** `/review/latest/`. The script and the checklist publish `/review/latest/` only at `release`. This page follows the script.

## Related pages

- [Verification Standard](verification-standard.md): the E2E and golden rules behind every gate.
- [Recovery Runbook](recovery-runbook.md): what to do when the live site breaks.
- [Start Work](start-work.md): how a Lead picks up AeroBeat work.
- [Menu Design](../architecture/menu-design.md): the agreed menu that 0.1.0 starts to ship.
- [Testing Strategy](../architecture/testing.md) and [Status, November 2026](../architecture/status-2026-11.md).

## Sources

- aerobeat-web-assembly/.plans/2026-12-01-release-process.md
- aerobeat-web-assembly/.plans/2026-11-30-aerobeat-verification-standard.md
- aerobeat-web-assembly/.plans/skill-draft-aerobeat-delivery.md
- aerobeat-web-assembly/.plans/archive/2026-11-08-bomb-core-collision.md
- aerobeat-web-assembly/README.md
- aerobeat-web-assembly/package.json
- aerobeat-web-assembly/scripts/release-fingerprint.js
- aerobeat-web-assembly/scripts/validate-shared-hash-provenance.js
- aerobeat-web-assembly/scripts/write-friend-game-bundle-manifest.js
- aerobeat-web-assembly/scripts/build-release.js
- aerobeat-web-assembly/scripts/release-target-policy.js
- aerobeat-web-assembly/scripts/bump-patch-version.js
- aerobeat-web-assembly/scripts/submit-release-to-github.js
- aerobeat-web-assembly/design/publish-review.sh
- aerobeat-web-assembly-menu-integration/design/publish-integration.sh
- aerobeat-web-assembly-menu-integration/scripts/build-integration-review.sh
- aerobeat-web-assembly/.plans/2026-12-01-release-tooling.md
- aerobeat-web-assembly/.plans/2026-12-01-release-0.1.0-proposal.md
- aerobeat-web-assembly/.plans/2026-12-01-ticket-board.md (origin/main)
- aerobeat-web-assembly/docs/release-checklist.md
- aerobeat-web-assembly/scripts/release/publish.sh
- aerobeat-web-assembly/releases/0.1.0/notes.md
- aerobeat-web-assembly/releases/perf-baseline.json
- aerobeat-web-assembly/scripts/ticket-board/BOARD_README.md and releases.json
- aerobeat-web-assembly-release-tooling/.plans/2026-12-01-release-tooling.md
- Git log of aerobeat-web-assembly, menu-integration and aerobeat-website, 2026-12-01 14:00–20:40 ET
- aerobeat-web-assembly-release-tooling/scripts/release-fingerprint.js
- aerobeat-website/README.md
- aerobeat-website/ops/deploy.sh
