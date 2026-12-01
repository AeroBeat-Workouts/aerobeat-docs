# Release Process

This page explains how an AeroBeat game build reaches the public site, how to check it and how to roll it back. Facts are as of 2026-12-01.

There are two processes right now:

- **Today (0.0.x):** a signed build is copied to the site by one deploy script. The live game is **0.0.158**. This is what actually runs, and what you use in an emergency.
- **New process (from 0.1.0):** Derrick approved a release process on 2026-12-01. It adds semantic versions, candidate branches, fixed freezes, staging, a human gate and immutable kept releases. **Most of its tooling is not built yet.** A Release Lead is building it on branch `release-tooling`.

Both are described below. Read [Verification Standard](verification-standard.md) first if you are about to ship anything. It sets the end-to-end test and golden rules that every release gate depends on.

## Terms used on this page

- **Assembly:** the repo `aerobeat-web-assembly`. It composes the game from sibling packages (`aerobeat-web-renderer`, `aerobeat-web-gameplay` and others) and builds the page the athlete opens.
- **Linked sibling:** a package the assembly depends on with a `file:../aerobeat-web-*` link in `package.json`. There are 14. The build uses whatever is checked out in each sibling folder, so their state matters.
- **Signed build:** the output of `npm run build:friend-game`. A script records the SHA-256 of every file and the commit of every linked sibling in `friend-game-bundle-manifest.json`.
- **Build stamp:** a string like `FRIEND-GAME-CPU-0.0.158-11cd43dc63635640d7453ea4`. It is the package version plus a hash of all source commits. It is compiled into the entry script, so you can read it from the live site.
- **Frozen snapshot:** a copy of a signed build kept under `aerobeat-web-assembly/.tmp/cpu-r<NNN>-verified-<commit>/`. Snapshots are never edited. They are what gets deployed and what you roll back to.
- **Release fingerprint:** a SHA-256 over the assembly's sources plus the exact commit and tree of each pinned sibling. It is computed by `scripts/release-fingerprint.js`.
- **Tuple:** the planned file that pins every repo's commit and version for one release. Not built yet.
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
2. Syncs `assets/` to S3 with one-year immutable caching, and everything else with `no-cache`. Both syncs use `--delete`. The root sync excludes `review/*`.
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

The previous release is only as safe as its snapshot folder. Do not delete `.tmp/cpu-r*-verified-*` folders. Because `deploy.sh` syncs with `--delete`, the old release's hashed assets are removed from S3 at each deploy; the snapshot on pico is the only copy.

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

As of 2026-12-01 the check fails in the canonical checkout: `aerobeat-web-content-authoring` is at `58ebd04`, but the pin is `8ad8488`. The `release-tooling` branch carries updated pins for content-authoring, content and gameplay.

### The older raw release proof

`npm run build-release` (`scripts/build-release.js`) writes an unminified build to `release/raw/<version>/` with `aerobeat-release-proof.json`. The target folder is claimed once and never overwritten. Set the base path explicitly:

```bash
AEROBEAT_BASE_PATH=/ npm run build-release
```

This path was used up to raw `0.0.70`. Later public releases used the signed build above. `npm run submit-release-to-github` only writes a dry-run JSON for version `0.0.1`; it never created a GitHub Release. As of 2026-12-01 the assembly repo has no GitHub Releases.

## Review pages (staging today)

Review pages are published separately under `/review/`, which the game deploy leaves alone. Both scripts sync to S3 and then invalidate only their own paths.

| What | Script (in `aerobeat-web-assembly`) | URL | Invalidated path |
| :--- | :--- | :--- | :--- |
| Theme demos, VR visual test, VR menu handoff | `design/publish-review.sh` | <https://www.aerobeat-workouts.com/review/> | `/review/*` |
| Menu integration build (branch `menu-integration`) | `scripts/build-integration-review.sh`, then `design/publish-integration.sh` | <https://www.aerobeat-workouts.com/review/integration/> | `/review/integration/*` |

The menu integration scripts exist only on the `menu-integration` branch. Read them in the separate checkout `aerobeat-web-assembly-menu-integration`.

## The new release process (policy from 0.1.0)

Derrick approved these rules on 2026-12-01. They are current policy. The tooling that enforces them is planned; see [What is not built yet](#what-is-not-built-yet).

### Versions

- The **product version** is semantic: `MAJOR.MINOR.PATCH`. The first release under this process is **0.1.0**. The `0.0.x` counter is retired.
- **Minor** bumps are for new features and visible changes, such as the new menu and themes, VR play, tiers or athlete score. They are frequent for now.
- **Patch** bumps are for fixes only.
- **Major** (1.0) is the public launch. That is Derrick's call.
- Each **sibling package** keeps its own semver. Its owning Lead bumps it when its bytes change.
- The **release record** pins every package's exact commit and version: `scripts/release-fingerprint.js` plus a tuple file. The release notes list them.

### Branches

- There are no long-lived release branches. Work lands on topic branches.
- One **Release Lead** owns a candidate branch, `release/<version>`. Topic branches fast-forward into it. No merge commits.
- At freeze, `main` of each repo fast-forwards to the frozen tuple.
- `menu-integration` becomes `main` through such a candidate, but only after Derrick approves the switch.

### Freezes

- Freezes happen at **fixed times**. Proposed: 06:00, 14:00 and 22:00 ET, as in the Apex project.
- Freeze when a meaningful set of features is proven. Ship early when everything is proven; otherwise the work slips to the next freeze.

### Gates, in order

1. **Source tests.** Each Lead's focused tests and repo checks (`npm run check`, `npm run test:unit`).
2. **Candidate build.** The Release Lead builds the candidate and runs every repo gate plus the release fingerprint check.
3. **Local E2E and goldens.** The full journeys run against the candidate build: menu, flat Play and Test, emulated VR, webcam with a fake camera, playlists from the API. Screenshots are compared with accepted goldens at 5% by default.
4. **Staging publish and public E2E.** The candidate is published under `/review/` on the same site. The same E2E runs against the public URL with the real API. The in-progress latest build may also be playable there at any time. AeroBeat is open source, so public access is fine.
5. **Human gate.** Derrick plays the staging build on Quest and desktop. He approves settled screenshots of key states.
6. **Publish.** Staging is promoted to the site root through the publish script, never by manual upload. The CDN is invalidated.
7. **Post-publish check.** A public E2E runs against the live URL. The version shown in the game must match the release.

Three further rules feed the gates:

- Every feature or bug fix comes with one or more E2E tests on real AeroBeat. They run before the change reaches `main` and again in the release checks.
- **Regression fixtures:** a common set of songs, maps, difficulties and modes is used in every release check.
- **Performance** checks are release gates: frame time on emulated Quest 2, load time and memory.

### Release notes, tags and the GitHub Release

- Each release has notes: version, a plain "What's new", component versions and known issues.
- The tag `v<version>` goes on each repo's release commit. Beads are closed.
- Each release is also a **GitHub Release** on `aerobeat-web-assembly`. Its artifact is the static game build, so a future installer can consume it.
- `aerobeat-workouts.com` keeps opening straight into the game. Website pages such as the policies sit beside it.

### Rollback

- A published release is never overwritten. Each release's build is kept as an immutable copy, for example `/releases/<version>/`.
- Fixes ship as the next patch.
- Rollback means re-promoting the previous kept release to the site root. That takes minutes.

### Roles

- **Release Lead** (a Task Lead): owns the candidate, the gates and publishing.
- **Feature Leads:** own their source tests and their packages' versions.
- **Coordinator:** schedules freezes and runs the human gate with Derrick.

## What is not built yet

As of 2026-12-01 the Release Lead's plan (`aerobeat-web-assembly-release-tooling/.plans/2026-12-01-release-tooling.md`, epic Bead `aerobeat-web-assembly-otnf`) lists this tooling. **All of it is planned; none has landed on `main`.** No release is published in that slice; 0.1.0 waits for Derrick to approve its contents.

| Piece | Planned file | What it will do |
| :--- | :--- | :--- |
| Version scheme | `scripts/release/version.js` | Version becomes `0.1.0`. Removes `version:patch`, the stale meta tag and the dry-run GitHub script. The build writes `version.json`. |
| Candidate and tuple | `scripts/release/tuple.js`, `releases/<version>/tuple.json` | Pins every linked sibling and theme package (repo, commit, version, clean or dirty). `verify` fails on drift. `freeze --apply` fast-forwards each repo's `main`. |
| Regression fixtures | `releases/fixtures.json` | Fixed BeatSaver maps pinned by version hash, covering Flow, Boxing, webcam, VR, short and long songs, plus the API daily playlist. |
| Gates | `scripts/release/gates.mjs --version=<v> [--url=<deployed>]` | Repo checks, E2E suites, golden diffs, performance. Writes `report.md` and `report.json` under `.tmp/release-gates/<v>/`. Exits 1 on a required failure. |
| Performance | `scripts/release/perf-release.mjs`, `releases/perf-baseline.json` | Emulated Quest 2 frame time, load to menu-ready, JS heap after a song. Fails on more than 20% regression against the previous release. 0.1.0 sets the first baseline. |
| Publish | `scripts/release/publish.sh <stage\|release\|promote\|rollback\|verify> <version>` | Stage to `/review/release/<v>/` and `/review/latest/`; GitHub Release `v<v>`; immutable `/releases/<v>/`; promote to root; rollback; live verify. Dry run unless `--apply`. |
| Freeze checklist | `docs/release-checklist.md` | The steps below. |

The planned freeze checklist:

1. At freeze time, proven topic branches fast-forward into `release/<v>`.
2. `tuple.js write`, commit the tuple, `tuple.js verify`.
3. Build the candidate and run `gates.mjs` locally. All required gates pass, or the release slips.
4. `publish.sh stage`, then the public E2E on staging.
5. Derrick plays staging on Quest and desktop and approves.
6. `publish.sh release`, then `publish.sh promote`, then `publish.sh verify`.
7. `tuple.js freeze --apply`, tag the repos, close Beads.

The release artifact for 0.1.0 is planned to be the **menu integration build** (`vite.integration.config.js`: the shared menu in front of the real game). It lives on branch `menu-integration` until Derrick approves the switch.

Open dependencies recorded in that plan:

- `ops/deploy.sh` must stop deleting `/releases/*`. Today its root sync uses `--delete` and excludes only `assets/*` and `review/*`.
- The root page's content security policy must match the `/review/` policy the build is tested under.
- Derrick must approve the contents of 0.1.0.

## Related pages

- [Verification Standard](verification-standard.md): the E2E and golden rules behind every gate.
- [Recovery Runbook](recovery-runbook.md): what to do when the live site breaks.
- [Start Work](start-work.md): how a Lead picks up AeroBeat work.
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
- aerobeat-web-assembly-release-tooling/.plans/2026-12-01-release-tooling.md
- aerobeat-web-assembly-release-tooling/scripts/release-fingerprint.js
- aerobeat-website/README.md
- aerobeat-website/ops/deploy.sh
