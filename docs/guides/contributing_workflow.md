# Contributing Workflow

This guide takes one code change to AeroBeat from a fresh clone to a finished, tested branch. AeroBeat is a set of JavaScript repos. Facts are as of 2026-12-01.

Read these first. This page links to them instead of repeating them:

- [How to start work](../operations/start-work.md): who decides what, plans, Beads (the task ledger) and how to report.
- [Verification standard](../operations/verification-standard.md): what counts as proof that a change works.
- [Release process](../operations/release-process.md): how a change reaches the public site.

!!! info "Not a programmer?"
    The [choreography guides](choreography/overview.md) explain how songs become Boxing and Flow charts.

## 1. Find the right repo

Use the [Repository Map](../architecture/repository-map.md). Each repo has one job. Its `README.md` says what it owns and what it does not. Read it, and the repo's active plan in `.plans/`, before you change anything.

## 2. Clone side by side

The game is built in `aerobeat-web-assembly`. It links its sibling packages with local `file:../aerobeat-web-<name>` dependencies, so every sibling must sit in the same parent folder:

```bash
mkdir aerobeat && cd aerobeat
git clone git@github.com:AeroBeat-Workouts/aerobeat-web-assembly.git
git clone git@github.com:AeroBeat-Workouts/aerobeat-web-gameplay.git
# ...and every other repo linked in aerobeat-web-assembly/package.json
```

Then install in each repo you touch:

```bash
cd aerobeat-web-gameplay && npm install
```

You need Node.js and npm. Browser tests need Playwright's Chromium: `npx playwright install chromium`.

## 3. Run the game locally

```bash
cd aerobeat-web-assembly
npm install
npm run dev    # Vite dev server on 127.0.0.1
```

The camera needs a secure context, so use `localhost` or HTTPS.

## 4. Work on a topic branch

- Make a **topic branch** for one change, for example `fix/flow-arrow-direction`.
- Keep the change inside the repo that owns it. Import other packages only through their public exports.
- Keep JSDoc types complete. The checks reject `any`.
- Update the repo README when behaviour or the public API changes.

## 5. Test and prove it

In the repo you changed:

```bash
npm run check         # static rules
npm test              # check + unit tests
npm run test:browser  # if the repo has browser tests
```

If you changed a package the game uses, also run `npm test` in `aerobeat-web-assembly`.

Unit tests are not enough on their own. Any change a person can see or do needs an **end-to-end (E2E) test**: an automated browser test that does what the person does, on the real build. Visual changes also need screenshots compared with approved reference screenshots ("goldens"). The rules and the existing E2E suites are in the [Verification standard](../operations/verification-standard.md). For server work, see [Testing Strategy](../architecture/testing.md).

## 6. Commit and hand off

- Write a commit message that says what changed and why.
- Stage the files you changed by name. Do not use `git add -A` in a shared checkout.
- Push your topic branch.
- Report what you tested: the E2E test file, the command and its output, plus golden diffs for visual work. Agent sessions report to the Coordinator as described in [How to start work](../operations/start-work.md#how-to-report).

## How your branch reaches the game

AeroBeat does not merge pull requests into `main`. `main` holds what is released, or about to be.

**Policy from 0.1.0** (approved 2026-12-01; its tooling is built on `main`):

1. The Release Lead (the agent session that owns releases) keeps a candidate branch, `release/<version>`.
2. At a freeze, proven topic branches **fast-forward** into the candidate. There are no merge commits, so rebase your branch onto the candidate if it has moved.
3. The candidate must pass the release gates, a staging run under `/review/` and Derrick's approval.
4. At freeze, each repo's `main` fast-forwards to the released commits.

As of 2026-12-02 no release has been published this way. The first, **0.1.0**, has a candidate branch (`release/0.1.0`) that has not yet passed its gates.

**How it works today (0.0.x):** releases up to the live 0.0.158 were cut from `main` of `aerobeat-web-assembly`, then built, signed and deployed by script. Derrick approves each publication. Details: [Release process](../operations/release-process.md#how-a-00x-release-ships-today).

The old Godot workflow is kept for history only in the [Godot-era archive](../archive/godot-era/guides/contributing_workflow.md).
