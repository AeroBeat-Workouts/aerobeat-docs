# How to start work on AeroBeat

This page tells an agent or developer how to pick up AeroBeat work from a cold start: who decides what, where the work records live, which branch to use, how to run the checks and how to report. Facts are as of 2026-12-01.

If you only read one thing: **read the owning repo's README and active plan, check its Beads and git state, keep the assigned current branch, prove the affected behavior on the real build, and report the test command and result.** Do not create or switch branches as an automatic recovery step; follow explicit assignment and release ownership.

## December 3 restart boundary

**Do not restart company playlist curation.** Derrick stopped new curation and canceled the undeployed shared song store. Existing scheduled originals continue serving unchanged; no replacement, date move, deletion or archive date is authorized. Old timers, reviewer passes and historical approvals do not lift the stop.

Before playlist, Home or entitlement work, read the [adopted transition plan](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/main/.plans/2026-12-03-safe-harbor-execution.md), its [qualified pitch](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/main/.plans/2026-12-03-safe-harbor-pitch.md), and the final local handoff `~/.dsh/projects/aerobeat/.curator-work/RESUME.md`. Its historical next steps are canceled. Do not recreate Curator/Reviewer sessions, replay draft scripts or merge held song-store branches as recovery.

Approved 0.1.3 work continues separately. Replacement Home, free upload/public-catalog gates and Pro Boxing are not shipped by adopting the direction; Boxing must change in the same approved release as the new Home. A bounded automatic For You composer has its own newer implementation plan, not authority to resume editorial curation or deploy the entire transition. See [current entitlements](../architecture/account-identity-and-entitlements.md#tiers) and [curation recovery](recovery-runbook.md#curation-is-stopped-preserve-serving-playlists). The product direction makes no legal eligibility guarantee.

## Terms used on this page

- **DSH:** the agent orchestration runtime that runs AeroBeat's agent sessions.
- **Session:** one running agent conversation in DSH. Each has a stable ID such as `session-43415b9f-...`.
- **Plan:** a Markdown file in a repo's `.plans/` folder. It is the human-readable record of one piece of work: goal, decisions, slices, status.
- **Bead:** one task in the Beads ledger, a dependency-aware task list stored in the repo's `.beads/` folder. The command-line tool is `bd`. Bead IDs look like `aerobeat-web-assembly-3r8t`.
- **Slice:** one bounded, shippable step of a plan.
- **Golden:** an approved reference screenshot that later screenshots are compared against.

## Who does what

AeroBeat work is split between one human and several kinds of agent session.

| Role | Who | Owns |
| :--- | :--- | :--- |
| **Derrick** | The human owner | Approves plans, goldens, releases and anything paid, public or credential-related. Plays builds on Quest and desktop. |
| **Coordinator** | Pico, session `session-43415b9f-d800-4133-977e-393b093a76a8` | Assigns Task Leads, answers routine questions, reconciles dependencies between Leads, schedules freezes and owns the human gate with Derrick. Does not implement. |
| **Task Lead** | One session per assignment | Owns one bounded assignment (for example menu themes, menu integration, VR gameplay, athlete score, theme kit). Implements and validates it, using ordinary worker subagents. Reports to the Coordinator. |
| **Release Lead** | A Task Lead | Owns the release candidate branch, the release gates and publishing. See [Release process](release-process.md). |
| **Former Curator Lead** | Curation stopped December 3 | Final handoff only; do not restart theme planning, refill, submission or scheduling. |
| **Former Reviewer Lead** | Curation stopped December 3 | Retain historical evidence; pending candidates are not authorized for publication. |
| **Docs gardener Lead** | A Task Lead | Keeps this documentation site current: adds new pages, marks or prunes stale ones. Plan: `aerobeat-docs/.plans/2026-12-01-docs-garden.md`. |

Rules that follow from this split:

- A Task Lead owns **one** assignment. It does not take over another Lead's area. If it needs a change in another Lead's files (for example `src/menu/` belongs to the menu themes Lead), it asks that Lead or offers a patch for their review.
- Completion, blockers and questions go to the Coordinator, using the Coordinator session ID given in the assignment.
- The Coordinator's answer counts as approval for routine decisions. These still need Derrick: credentials, paid or public actions, `sudo`, and undoing a human stop.
- Historical curation status APIs still exist, but no new curation or pending-candidate publication is authorized. Distinct reviewer evidence is not permission to lift the December 3 stop. Details: [Playlists and curation](../architecture/playlists-and-curation.md).

## Start-of-session checklist

Do these in order before changing anything.

1. **Find the owning repo.** Use the [Repository Map](../architecture/repository-map.md). All repos are checked out side by side under one folder (on the agent machines, `~/.dsh/projects/aerobeat/`).
2. **Read its `README.md`.** Each README says what the repo owns and what it does not.
3. **Read the active plan** in that repo's `.plans/`. Plans are dated, for example `.plans/2026-12-01-athlete-score.md`. Most game plans live in `aerobeat-web-assembly/.plans/`. Server, accounts and generation plans live in `gambit-bsgen/.plans/`.
4. **Read the verification standard:** `aerobeat-web-assembly/.plans/2026-11-30-aerobeat-verification-standard.md`. It applies to every Task Lead slice. Summary below and in [Verification standard](verification-standard.md).
5. **Check Beads and claim your task:**

    ```bash
    bd ready --json                                   # tasks with no open blockers
    bd show <id>                                      # one task
    bd update <id> --status in_progress --json        # claim it
    bd create "<title>"                               # record newly found work
    bd close <id> --reason "<what was done>" --json   # close it
    ```

    Run `bd` inside the repo that owns the work. Most AeroBeat repos have a `.beads/` folder. Some do not (for example `gambit-bsgen`, `aerobeat-web-hash`); those record work in their plans.

    To see all AeroBeat work and known bugs in one place, use the **ticket board**, a GitHub Project on the AeroBeat-Workouts org that mirrors the Beads every hour. It is a view, not a second tracker: change the Bead, never the GitHub issue. A ticket reaches Done only when it ships in a live release that passed its E2E. See the [Release process](release-process.md) for the current release-ledger workflow.
6. **Check git state:** `git status --short` and `git branch --show-current`. Do not overwrite someone else's uncommitted changes.

## Branches and checkouts

| Branch | Purpose |
| :--- | :--- |
| `main` | Canonical source, not proof of the deployed game. It may differ from a kept release or an owner's integration checkout. Read the release tuple and deployed version metadata. |
| Topic branches | Existing bounded work branches, for example `theme-kit-verbs`. Use the branch in the assignment; do not create a new one or switch a shared checkout unprompted. |
| `menu-integration` | Assembly integration worktree, checked out separately at `aerobeat-web-assembly-menu-integration`. It can contain private next-release work while a frozen older artifact awaits acceptance. Never publish its current HEAD as a frozen candidate by assumption. |
| `release/<version>` | Release Lead-owned candidates. A branch, tag, source commit and actual built commit can differ; use the [current release state](release-process.md#current-release-state), not an old branch inventory, for publication truth. |

There are no long-lived release branches.

### Side checkouts

The agent machines hold extra checkouts of `aerobeat-web-assembly` as git worktrees, next to the main checkout:

- `aerobeat-web-assembly-*-candidate`, `-fullgame-preview`, `-r149probe`: **disposable snapshot copies** of old candidate builds, mostly on a detached HEAD. Do not do new work in them. They can be cleaned up once nothing uses them.
- `aerobeat-web-assembly-menu-integration`, `-release-tooling`, `-theme-kit-components`, `-theme-kit-pipeline`, `-theme-kit-verbs`: **live topic-branch worktrees** owned by a Task Lead. Leave them alone unless they are yours.
- `aerobeat-web-contracts-theme-kit`: a worktree of `aerobeat-web-contracts` on branch `theme-kit-schema`.

To see which worktree is on which branch: `git -C aerobeat-web-assembly worktree list`.

## How packages link together

The game is built in `aerobeat-web-assembly`. It pulls in its sibling packages through local `file:` dependencies in `package.json`, for example:

```json
"@aerobeat/web-gameplay": "file:../aerobeat-web-gameplay"
```

So:

- Every sibling repo must be checked out next to `aerobeat-web-assembly`, under the same parent folder.
- A change in a sibling repo is picked up by the game straight from that sibling's working tree. Run `npm install` in the repo you touch.
- On `main` the game links 14 packages: web-audio, -content, -content-authoring, -contracts, -cv, -gameplay, -hash, -input, -renderer, -style, -ui, -vendor-beatsaver, -vendor-mediapipe and -video.
- The `menu-integration` branch also links the theme repos (`file:../aerobeat-theme-frutiger-aero` and the aqua theme) the same way.
- A release pins each package's exact commit and version with `scripts/release-fingerprint.js`.

Clone and setup steps for a fresh machine are in the [Contributing Workflow](../guides/contributing_workflow.md).

## Running the checks

Run checks in the repo you changed, then in `aerobeat-web-assembly` if the game uses that package.

```bash
npm run check         # static rules: JSDoc with no `any`, public-import boundaries, component rules, console noise
npm run test:unit     # unit tests and validators (where the repo defines it)
npm test              # check + unit tests
npm run test:browser  # real Chromium through Playwright, where the repo has browser tests
```

Not every repo has every script. For example, `aerobeat-web-api` and `aerobeat-web-vendor-cognito` have `test` but no `check`. Look at the repo's `package.json` `scripts` block.

Other useful commands in `aerobeat-web-assembly`:

| Command | What it does |
| :--- | :--- |
| `npm run dev` | Vite dev server on `127.0.0.1`. Use `localhost` or HTTPS, because the camera needs a secure context. |
| `npm run build` | Production Vite build. |
| `npm run test:e2e-integration` | On the `menu-integration` branch only: end-to-end journeys through the menu and the real game. |

Browser tests need Playwright's Chromium: `npx playwright install chromium`.

For server work see [Testing Strategy](../architecture/testing.md).

## The verification standard

Derrick set this on 2026-11-30 for every Task Lead slice. Unit tests alone do not complete a slice.

1. **An end-to-end test of the real user journey.** Any slice that changes what a user sees or does ships an automated test that does what a human would, on the real build. For example: search BeatSaver, import a song, start Test, enter VR (emulated), hit a note, see the score. "The page loads with no console errors" is not an end-to-end test.
2. **Run it against the deployed target** when one exists. For review pages that means the public `https://www.aerobeat-workouts.com/review/...` URL, with BeatSaver and the AeroBeat API called for real, not mocked.
3. **Visual checks against goldens.** Screenshots are compared pixel by pixel with an accepted golden. The default tolerance is 5%. A golden is "accepted" only when Derrick approves it; until then it is a candidate. Keep goldens in a folder with a manifest (state, viewport, build, date, status).

Full text: [Verification standard](verification-standard.md).

## How to report

Task Leads report to the Coordinator only at milestones: a real question, a blocker, ready for review, or complete. Do not send step-by-step progress; each message wakes the Coordinator.

Start each report with a visible tag and say where to reply:

- `[question]` the assignment or Bead, your session ID, the specific decision you need, and what you are doing meanwhile.
- `[blocked]` what you checked, the observed blocker, what you need, and the next step once unblocked.
- `[complete]` the files changed, **the end-to-end test file, the command and its output**, golden diff metrics and diff images for visual work, remaining gaps, and the next integration step.

The Coordinator rejects a `[complete]` report that lacks the end-to-end test output or, for visual work, the golden diffs.

Keep durable state in the repo, not in chat:

- Update the plan's status and next step.
- Close or update the Beads.
- Commit and push finished work to your topic branch. Stage explicit files; never `git add -A` in a shared tree.

## Safety rails

- **Never commit secrets:** keys, tokens, passwords. AWS and Stripe secrets live in AWS Secrets Manager, not in repos.
- **Ask first** before anything public, paid or off-machine that your assignment does not already cover: publishing a release, sending messages, spending money, using a credential somewhere new.
- **Publishing goes through scripts**, never manual uploads. The release flow is in [Release process](release-process.md). If production breaks, use the [Recovery runbook](recovery-runbook.md).

## Sources

- aerobeat-web-assembly/README.md
- aerobeat-web-assembly/package.json
- aerobeat-web-assembly-menu-integration/package.json
- aerobeat-web-assembly-menu-integration/.plans/2026-12-01-menu-integration.md
- aerobeat-web-assembly/.plans/2026-12-01-release-process.md
- aerobeat-web-assembly/.plans/2026-12-01-ticket-board.md
- aerobeat-web-assembly/.plans/2026-11-30-aerobeat-verification-standard.md
- aerobeat-web-assembly/.plans/2026-12-01-theme-kit.md
- aerobeat-web-assembly/.beads/README.md
- gambit-bsgen/.plans/2026-12-01-aerobeat-tiers-v2.md
- aerobeat-docs/.plans/2026-12-01-docs-garden.md
- aerobeat-docs/docs/guides/contributing_workflow.md
- Shared DSH workspace rules (generic orchestration rails only)
