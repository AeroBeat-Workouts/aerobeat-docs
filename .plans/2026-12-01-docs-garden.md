# AeroBeat docs garden

Status: ACTIVE. Owner: docs gardener Task Lead (session under Coordinator Pico, session-43415b9f-d800-4133-977e-393b093a76a8).

## RESUME — 2026-12-02 11:55 ET

- **Assignment:** ongoing public-docs gardener, not product implementation. Own this repo on `main`; read sibling repos and their plans without changing their code or branches. Daily updates; report weekly or on major change to the Coordinator below. Do not mark the recurring goal complete after one pass.
- **Current state:** first pass and broad stale-page cleanup are pushed. Latest gardener pass: `62f1d23` (2026-12-02 07:30 ET, 17 pages, strict build passed). Subsequent sibling-owned docs commit: `f873f1a` (copyright/DMCA API routes). Do not overwrite it. Earlier milestones: `5c0a2d5` new operations/architecture pages; `4186aac` overview; `91a9030` architecture cleanup; `450f963` guides/GDD; `0f72fb8` friends; `d52dd4d` menu/release process; `9c6a036` and `b61f8e4` friends fixes.
- **Release snapshot, not a current claim:** at 07:30 ET, 0.1.0 was a candidate (`release/0.1.0` cut `523da77`, 18-component tuple), not released. Gates had failed; no GitHub Release/tag; release URLs returned 403; stable root served 0.0.158. Recheck before editing: next target was the 14:00 ET freeze. Sources: assembly release-process/tooling/proposal plans, release branch, gate reports in the release-tooling checkout, actual public URLs and GitHub Releases.
- **Open work / next pass:** inspect changes since 2026-12-02 07:30 ET; refresh release-process, changelog and status from actual release evidence, plus changed API/friends/themes/recovery pages. Verify whether previously reported findings are resolved before repeating them. The status page retains filename `docs/architecture/status-2026-11.md`. Inventory `.plans/2026-12-01-docs-inventory.md` is a historical first-pass assessment, not proof every row remains current.
- **Working-tree caution (11:55 ET):** `docs/architecture/generated-chart-service-api.md` has an uncommitted edit not made by this current turn; leave it unstaged until its owner is reconciled. Untracked `.beads.gate.lock` and the two October 15 plans predate this assignment; preserve them. `bd ready --json` previously failed with missing `is_blocked` column; no gardener Bead was successfully claimed. Do not silently repair the shared ledger.
- **Validation/delivery:** from the docs repo run `venv/bin/mkdocs build --strict` and check the actual exit status, not a grep pipeline's status. Inspect diff for secrets and stale links; stage only owned files; commit and push `main`; verify upstream status and the Publish Docs workflow/public pages. No new screenshots or product release claims are needed for a prose-only update. Publishing docs is assigned; releasing the game is not.
- **Scheduling:** persistent timer `schedule-1`, revision 0, interval 86400 seconds, ARMED; next due 2026-12-02 15:36:47 ET. Scheduled wait `schedule-3` was set for 15:36 ET the same day; inspect native state before modifying. Keep the daily timer armed. No background jobs or running children at this checkpoint; stored children need not be restarted.
- **Contacts:** only owning Coordinator is local Pico `session-43415b9f-d800-4133-977e-393b093a76a8`; use `peer_message` for a real question/blocker, major change or weekly report, not acknowledgements. Coordinator routes code findings to Release, bsgen, athlete-score, friends and theme Leads. Release Lead short ID `session-4c3a4f76`, ticket-board Lead short ID `session-1514811d`, and Spark Center short ID `session-0c20067c` are historical source references, not full routable addresses: discover exact IDs before contacting. Do not invent them or take over their work.
- **Reusable children (all stored/ready):** daily pass `41cebf71-72ba-476a-b2ce-81694e7c2354`; friends fixes `ee633d49-9f5f-42e9-be59-65a0335ffddf`; menu/release docs `f7f0148f-0d92-44db-8dc2-57b912562d88`. Prefer bounded standalone tasks when context differs; collect and inspect results before committing.
- **Publication boundary:** session IDs and generic AWS resource names are approved public. Never publish account numbers, CloudFront IDs, IAM key IDs, secrets or private memory; use home-relative operational paths. Preserve human release/stable-promotion gates.

## Goal

aerobeat-docs is the recovery source for agents and developers: if sessions are wiped or production halts, the docs alone must be enough to rebuild, republish and roll back. Treat it as a garden: add what's new, prune what's stale.

## Sources of truth (read-only)

- `.plans/` in aerobeat-web-assembly, aerobeat-web-assembly-menu-integration (branch `menu-integration`), gambit-bsgen, the theme repos.
- READMEs of aerobeat-bsgen-service, aerobeat-web-api, aerobeat-web-contracts, theme repos, aerobeat-website.
- Plans: verification standard, release process, tiers v2, curation, athlete score, theme kit, Spark-first generation, capture data.

## First pass (2026-12-01)

1. Inventory pages and mark stale ones.
2. Write or refresh: architecture overview, how to start work, release process, verification standard, themes and theme kit, playlists and curation, API contract, VR/webcam input, athlete score, recovery runbook.
3. `mkdocs build --strict` passes; commit and push main.

New section: `docs/operations/` (how to start work, release process, verification standard, recovery runbook).

## Daily pass

Check new commits and plans since the last pass (`git log --since`), update pages, prune stale ones, strict build, push. Record each pass's date below.

## Pass log

- 2026-12-01: first pass done (5c0a2d5 pages, then overview/status/repo-map/index refresh). Next: work down stale rows in `.plans/2026-12-01-docs-inventory.md`.
- 2026-12-01 evening: all inventory stale rows fixed (91a9030, 450f963); friends and social page + API contract to bsgen cf146e3 (0f72fb8). Next: menu-design and release-0.1.0-proposal plans.
- 2026-12-02 morning: 0.1.0 candidate (not released), overnight changes, 17 pages.

## Publication rule (Coordinator, 2026-12-01)

Fleet session IDs and generic AWS resource names (bucket, table, Lambda names) may appear in public docs. Never publish the AWS account number, CloudFront distribution ID, IAM key IDs or any secret.
