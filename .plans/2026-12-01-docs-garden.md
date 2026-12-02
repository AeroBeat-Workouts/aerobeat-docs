# AeroBeat docs garden

Status: ACTIVE. Owner: docs gardener Task Lead (session under Coordinator Pico, session-43415b9f-d800-4133-977e-393b093a76a8).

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
