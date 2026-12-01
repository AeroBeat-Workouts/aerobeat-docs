# AeroBeat docs inventory, 2026-12-01

Part of the docs garden (`.plans/2026-12-01-docs-garden.md`, first pass, step 1). Written by the docs gardener Lead's worker. No page below was edited by this inventory; each row is a proposed fix.

Scope: every page under `docs/` except `docs/archive/`. Compared against the status page, `aerobeat-web-assembly/.plans/2026-11-*` and `2026-12-*`, the `menu-integration` plan, `gambit-bsgen/.plans/2026-1*`, the `aerobeat-bsgen-service` README and the repo folder list.

Status key:

- **current:** accurate; at most a minor polish.
- **stale:** says something that is no longer true, or misses something a cold reader needs.
- **planned-ok:** describes unbuilt ideas and is labelled as planned; only small cleanups.
- **archive-candidate:** mostly Godot-era or superseded; move to `docs/archive/godot-era/` and replace with a short current page if needed.

## Facts that drive most fixes (as of 2026-12-01)

1. **Playlists are no longer "future".** Tiers v2 (approved 2026-12-01, slice 1 live): guests and free athletes play a curated daily playlist (about 20 minutes, 3–4 songs); paid athletes get a library (12 new songs a day), the playlist archive and the For You group (Recommended, Popular, New To You). The first real daily, "December Kickoff", releases 00:00 ET on 2026-12-02. API routes: `/v1/picks`, `/v1/picks/today`, `/v1/library`, `/v1/playlists/*`, `/v1/activity`, `/v1/stats/popular`, admin curation routes. New stores: DynamoDB `aerobeat-meta`, `aerobeat-activity`.
2. **Theme rename.** `helvetica-aqua` became **frutiger-aqua** on 2026-12-01 (repo `aerobeat-theme-frutiger-aqua`). A third theme exists: `aerobeat-theme-winter-holidays`. The theme kit plan (approved 2026-12-01) targets four themes a week from January.
3. **Menu integration.** Branch `menu-integration` (checkout `aerobeat-web-assembly-menu-integration`) puts the 3D menu, themes, webcam wrists and VR into the real game. Published for review at `https://www.aerobeat-workouts.com/review/integration/`. Not on `main`, not live.
4. **VR gameplay on Quest is being built** (VR gameplay Lead). Several pages still say VR is "later" or that gameplay is flat-screen only.
5. **Athlete score** (approved 2026-12-01, no code yet): no difficulty menu; the game picks and switches charts using a star-based rating.
6. **Process:** verification standard (2026-11-30) and release process (2026-12-01; first semver release `0.1.0`, staging under `/review/`, GitHub Release on `aerobeat-web-assembly`).
7. **Generation:** Spark-first workers, AWS GPUs as overflow (decided 2026-11-30); backfill on hold pending the map-format audit.

## Architecture pages

| Page | Status | What is stale and the fix |
| :--- | :--- | :--- |
| `architecture/status-2026-11.md` | stale | (a) "Playlists and batch upload. Designed as paid features. Not built." is wrong: daily playlists are free, slice 1 is live. (b) 3D menu themes named "Frutiger Aero, Helvetica Aqua"; rename to frutiger-aqua and add winter-holidays. (c) "The game's menus do not call [the API] yet" is still true on `main`, but `menu-integration` now loads API playlists; say so. (d) GPU workers: replace "running workers there is the next step" with Spark-first plus AWS overflow. (e) Repos list misses `aerobeat-theme-frutiger-aqua`, `aerobeat-theme-winter-holidays`, `gambit-bsgen`. (f) No mention of VR gameplay, athlete score, theme kit or the 0.1.0 release process. Fix: freeze this page as the November snapshot and add `status-2026-12.md`, or update in place and retitle. |
| `architecture/overview.md` | stale | Accurate for `main` 0.0.158, but misses: the `menu-integration` build (menu as front door, playlist advance, VR one-session menu → song), VR gameplay in progress, athlete score replacing difficulty choice, tiers v2 playlists. "What was dropped" is fine. Fix: add a short "Built, not yet live" section linking the new pages (themes-and-theme-kit, playlists-and-curation, vr-and-webcam-input, athlete-score). |
| `architecture/topology.md` | current | Minor: support repos should name the theme repos; add `gambit-bsgen` (bsgen fork, `GambitGamesLLC/bsgen`) as the generator source used by workers. |
| `architecture/repository-map.md` | stale | See "Repository map gaps" below. |
| `architecture/repo-structure-reference.md` | current | Minor: add the theme repo shape (`aerobeat-theme-*`, `check`/`test` scripts, assets) and `src/integration/` + `integration.html` on the `menu-integration` branch. |
| `architecture/account-identity-and-entitlements.md` | stale | Has a "Superseded (2026-12-01)" banner, but the old tier table stays below it, including "Playlists and batch upload (planned)". The API page now says athlete records also hold roles, preferences and athlete rating; this page doesn't. "Not built yet" omits capture data (draft, `gambit-bsgen/.plans/2026-12-01-aerobeat-capture-data.md`). Fix: replace the table with the tiers v2 table, add roles/rating fields, note capture flag as planned. |
| `architecture/backend_api.md` | stale | Route list stops at the Nov 30 API: missing `/v1/picks`, `/v1/picks/today`, `/v1/library`, `/v1/playlists/*`, `/v1/activity`, `/v1/stats/popular`, admin settings/curation/calendar/stats routes; `/v1/requests` is now an alias of `/v1/picks`. Store table misses `aerobeat-meta` and `aerobeat-activity`. "Not built yet: Playlist ... endpoints" and "Score sync ... stay in the browser" are wrong now (activity records plays and scores). GPU workers line should say Spark-first. Fix: regenerate the route list from `generated-chart-service-api.md` or reduce this page to a pointer to it. |
| `architecture/generated-chart-service-api.md` | current | Dated 2026-12-01 against bsgen-service `b4ad303`. Keep. Note: it cites `aerobeat-vendor-aws/ops/curation/README.md` (outside docs). Capture routes (`/v1/captures`) are a draft plan; add them only when built. |
| `architecture/ugc-api-manager-topology.md` | stale | "Wire `aerobeat-web-api` into `aerobeat-web-assembly` ... has not started": the `menu-integration` branch now calls the tiers v2 API for playlists (`src/integration/api-content.js`); whether it goes through `aerobeat-web-api` needs checking. The example surface lacks picks/library/playlists helpers. File name still says "ugc". Fix: update "Next step", list the v2 calls, and consider renaming to `browser-api-manager.md` (needs nav edit). |
| `architecture/content-model.md` | archive-candidate | Body is Godot-era schema direction: "authored YAML records", Set as durable linker, coaching and environment notes, playlists as "future multi-song grouping". Only the top note box is current. Fix: archive the body; keep a short page: song package `aerobeat.song-package.v6` in IndexedDB, `AEROPKG1` export, collections, five charts per song on one beat grid, server playlists (tiers v2). |
| `architecture/beatsaver-flow-v1-conversion.md` | stale | Covered by a "Partly out of date" banner (`flow_colliders_v1`). Acceptable for now. Fix later: fold the banner facts into the body; add the converter-version note from the map-format audit (`CONVERTER_VERSION` hard-coded). |
| `architecture/beatsaver-boxing-v1-conversion.md` | stale | Banner covers the two Boxing charts. **Contains a private local path** (`/home/derrick/.openclaw/workspace/...`) in "Relationship to other docs". Fix: replace with a repo-relative reference or delete the bullet; then same body fold-in as Flow. |
| `architecture/performance.md` | stale | "VR is optional ... gameplay is designed for a flat screen and camera" is outdated (Quest gameplay in progress). Missing the release-gate performance checks (frame time on emulated Quest 2, load time, memory) and `npm run perf:vr-judge`. Fix: add a VR/Quest section and link the release process. |
| `architecture/security.md` | stale | Dated 2026-11-30. "Scores are local only today" is wrong now that `/v1/activity` records plays and scores. Missing: public `/review/` pages (staging is public by decision), curation actor headers, capture data (planned: private S3, 90-day expiry). Fix: update known gaps and add these three points. |
| `architecture/testing.md` | stale | Missing the verification standard (E2E of real journeys against the deployed target, goldens at 5%, Derrick-accepted goldens), `npm run test:e2e-integration` on `menu-integration`, emulated VR (IWER) and fake-webcam journeys, and the release-gate order. "Human playtest: phone or PC" should add Quest. Fix: add a section linking `operations/verification-standard.md` and `operations/release-process.md`. |

## Repository map gaps (`architecture/repository-map.md`)

| Repo or folder | In the map? | Fix |
| :--- | :--- | :--- |
| `aerobeat-theme-frutiger-aero` | yes | Keep. |
| `aerobeat-theme-helvetica-aqua` | yes, but renamed | Replace with `aerobeat-theme-frutiger-aqua`. The local folder `aerobeat-theme-helvetica-aqua` now points at the `aerobeat-theme-frutiger-aqua` remote (same commit `b49b33f`); `menu-integration/package.json` still links `file:../aerobeat-theme-helvetica-aqua`. |
| `aerobeat-theme-frutiger-aqua` | **missing** | Add. |
| `aerobeat-theme-winter-holidays` | **missing** | Add (first theme-kit pilot, Christmas week). |
| `aerobeat-web-contracts-theme-kit` | **missing** | Not a separate repo: a worktree of `aerobeat-web-contracts` on branch `theme-kit-schema`. Mention under side checkouts, not as a repo. Also note `aerobeat-web-contracts` owns the menu theme contract (`aerobeat/menu_theme`) and theme kit schema. |
| `gambit-bsgen` | **missing** | Add under the server: fork of upstream `cata02222/bsgen` at `GambitGamesLLC/bsgen` (a different GitHub org, AGPL-3.0), the AI map generator the workers run; its `.plans/` hold the server, accounts, tiers and generation plans. |
| `gambit-beatweaver` | missing | Add one line as superseded (stalled BeatWeaver automapper, replaced by bsgen in Oct 2026), or leave out. |
| `aerobeat-website` | yes | Keep. Add that `/review/` is published separately by `aerobeat-web-assembly/design/publish-review.sh`. |
| `aerobeat-e2e-testing` | yes | Keep. |
| `aerobeat-web-assembly-*` side checkouts | missing | Add a short note: `*-candidate`, `-fullgame-preview`, `-r149probe` are disposable snapshots; `-menu-integration`, `-release-tooling`, `-theme-kit-*` are live topic-branch worktrees. Point to `operations/start-work.md`. |
| `awa-00c0137`, `aero-bisect-*`, `aero-clean-check`, `aerobeat-input-baseline-*` | missing | Scratch/bisect folders on the agent machine, not GitHub repos. Leave out of the map. |
| Godot-era table | yes | Line "Gameplay input is camera only" is stale: Quest controllers are being added for gameplay. |

## Operations (new section)

| Page | Status | What is stale and the fix |
| :--- | :--- | :--- |
| `operations/start-work.md` | current | Written 2026-12-01 in this pass. |
| `operations/*` (others) | n/a | Written in parallel. The `mkdocs.yml` nav has no Operations section yet; add one (owner of `mkdocs.yml`). |

## Home, releases, guides, GDD, licensing

| Page | Status | What is stale and the fix |
| :--- | :--- | :--- |
| `index.md` | current | Accurate for 0.0.158. Add a "built, not yet live" line (menu, themes, VR, daily playlists) and a link to the new Operations section. |
| `CODE_OF_CONDUCT.md` | current | None. |
| `releases/changelog.md` | stale | `scripts/generate_changelog.py` (and `scripts/create_placeholders.py`) read releases from `aerobeat-assembly-community`, the Godot repo. Fix: point at `AeroBeat-Workouts/aerobeat-web-assembly` GitHub Releases (release decision 4), and say the first semver release is `0.1.0`. |
| `guides/contributing_workflow.md` | stale | "Open a pull request against `main`" conflicts with the release process (topic branches fast-forward into `release/<version>`, no merge commits; `main` moves at freeze). No mention of the verification standard. Fix: link `operations/start-work.md`, `verification-standard.md`, `release-process.md`. |
| `guides/calibration.md` | current | None. |
| `guides/accessibility.md` | stale | Lists "no squats", "no knee strikes", "zen" and similar as if current; none exist as modifiers. "XR comfort paths later" misses the VR work. Fix: list the real Game Setup options; mark the rest planned. |
| `guides/modding_quickstart.md` | stale | Titled "Creator Quickstart" but is a checklist for docs writers. Fix: rewrite as "import a BeatSaver map or ZIP" plus a pointer to the theme kit for theme authors. |
| `guides/cosmetics.md` | planned-ok | Lists Godot-archive pages as "adjacent current-truth context". Relabel as historical. |
| `guides/choreography/overview.md` | stale | "Song → Chart → Set → Workout" and "publish ... through the appropriate tooling" are Godot-era. Fix: explain charts come from BeatSaver conversion and bsgen. |
| `guides/choreography/boxing.md` | stale | Teaches a YAML `beats:` list and Sets with environment/coaching; "do not teach `knee_*`" contradicts the shipped knee chart `boxing_collider_knee_v1`. Fix: document the real chart format and knee strikes. |
| `guides/choreography/flow.md` | stale | "Durable YAML encoding is still being rewritten", `burst` schema, long portal history. Fix: point to the Flow conversion page; archive the portal history. |
| `gdd/concept.md` | stale | Playlists listed as a later idea; "Premium raises limits on generated charts" predates tiers v2; "designed for a flat screen" ignores Quest gameplay. Fix: update those three lines. |
| `gdd/art/overview.md` | stale | Avatars/coach identity and "current docs slice"; no mention of the theme system. Fix: rewrite around themes and the theme kit. |
| `gdd/economy/currency.md` | planned-ok | Godot leftovers (`user_profile.tres`, `.res`); Easy/Normal/Hard/Pro multipliers clash with athlete score. Remove engine terms; add an adaptive-difficulty note. |
| `gdd/gameplay/boxing.md` | current | None. |
| `gdd/gameplay/flow.md` | current | None. |
| `gdd/gameplay/view-modes.md` | archive-candidate | Built on Godot-era "Portal View" / "Track View"; says mobile is follow-on though the game runs on phones. Archive; replace with a short page on Boxing lanes/grid, the 3D menu and WebXR. |
| `gdd/gamification/overview.md` | planned-ok | Drop or relabel Godot-archive "See also" links; remove "current docs slice" jargon. |
| `gdd/gamification/quests.md` | planned-ok | None. |
| `gdd/glossary/terms.md` | stale | "Playlist: A planned grouping ... Not built." Missing: athlete score, theme, theme kit, verb, For You, daily playlist, Task Lead. Fix: update Playlist; add terms. |
| `gdd/input-system/agnostic-input.md` | stale | Lists JoyCon as future (contradicts concept.md); puts XR under future though Quest gameplay is in progress; describes webcam wrist and VR menu navigation as current though they are not live. Fix: drop JoyCon; label VR and new menu input as in progress on `menu-integration`. |
| `gdd/meta/locker_room.md` | planned-ok | Remove `LockerRoom.tscn`, `AeroCosmeticResource`, `AeroUserProfile`. |
| `gdd/meta/preferences.md` | stale | No "planned" label; lists Portal/Track view, Preferred Difficulty (gone under athlete score), Avatar/Coach visibility. Fix: list real Game Setup settings and the paid theme picker; label the rest planned. |
| `gdd/meta/profile.md` | planned-ok | Mark archive links historical. |
| `gdd/modifiers/accessibility.md` | planned-ok | Page has a planned banner; nav label lacks "(planned)". |
| `gdd/modifiers/difficulty.md` | planned-ok | Nav label lacks "(planned)"; add note that athlete score removes difficulty choice. |
| `gdd/releases/digital-stores-and-arcades.md` | planned-ok | "VR ... later" and "community edition" wording; reword. Release decision 4 (GitHub Release artifact for a future installer) is relevant here. |
| `gdd/roadmap/future-roadmap.md` | stale | Phase 1 promises Workout Points and streaks; omits daily playlists, athlete score, theme kit, Quest VR, 0.1.0; lists mobile as future. Rewrite from the 2026-12-01 plans. |
| `gdd/social/crews.md` | planned-ok | Mentions a "Lobby Browser" that exists nowhere; minor. |
| `gdd/user-content/overview.md` | stale | "This docs pass removes ..." meta text; playlists called future; nothing on themes. Rewrite; consider merging with community-creations. |
| `gdd/user-content/community-creations.md` | stale | Mixes current and planned without labels; playlists "future"; environments "sibling system" (now themes); ends on workout points. Rewrite around playlists and themes. |
| `licensing/index.md`, `creative.md`, `commercial.md`, `hardware.md`, `attribution.md`, `CONTRIBUTING.md` | current | None. |
| `licensing/engineers.md` | current | MIT repo list could add the `aerobeat-theme-*` repos. |
| `licensing/CLA.md` | current | Correctly marked historical. |

## Cross-cutting issues

- **Nav labels vs content.** `mkdocs.yml` lacks "(planned)" on Modifiers → Accessibility and Difficulty; Preferences, Future Roadmap, View Modes and both User Content pages mix current and planned without labels. No Operations section in nav yet.
- **"This docs slice/pass" meta wording** appears on about 8 GDD/guide pages. Remove it; it is about editing, not the product.
- **Godot vocabulary** (Portal/Track, Workout packages, Set → environment/coaching, `.tscn`/`.tres`, community edition) remains in GDD and choreography pages.
- **Private path in a public page:** `architecture/beatsaver-boxing-v1-conversion.md` (see row). Fix first.

## Contradictions between sources

1. **Release process plan:** header says "Status: DRAFT" but a "Decisions (Derrick, 2026-12-01)" section follows. Decision 3 (fixed freezes at 06:00, 14:00, 22:00 ET, proposed) contradicts "Freezes: no fixed daily schedule yet". Decision 2 (staging under `/review/`) contradicts gate 4's example path `/staging/<version>/`.
2. **`aerobeat-bsgen-service/README.md`** says "Status: Pre-AWS ... Not yet built: AWS provisioning and `aerobeat-vendor-aws`, playlist and batch endpoints", while the API is live on AWS with playlist routes. The README (not docs) is stale.
3. **Status page vs tiers v2:** status says playlists are paid and unbuilt; tiers v2 makes the daily playlist the free experience and slice 1 is live.
4. **Accounts page vs API page:** the accounts page keeps the superseded tier table (free 3/day, paid 50/day) under a banner; the API page has the v2 rules (12 new songs a day for paid).
5. **Theme naming:** plans and theme repo use `frutiger-aqua`; `menu-integration/package.json` and its plan still use `helvetica-aqua`; the plan says to update pins and labels "when that lands".
6. **Beads coverage:** shared rules say to claim a Bead before work, but `gambit-bsgen` and `aerobeat-web-hash` have no `.beads/`; server work there is tracked in plans only.
7. **Contributing workflow vs release process:** "pull request against `main`" vs fast-forward into `release/<version>` and `main` moving only at freeze.
