# Contributing Workflow

This guide covers a code change to AeroBeat, from clone to merged change. AeroBeat is a set of JavaScript repos; there is no Godot editor step any more.

!!! info "Not a programmer?"
    Choreography notes for [Boxing](choreography/boxing.md) and [Flow](choreography/flow.md) are in the guides section.

## 1. Find the right repo

Use the [Repository Map](../architecture/repository-map.md). Each repo has one job, and its README says what it does and does not own. Read the README before you change anything.

## 2. Clone side by side

Web packages depend on each other through local `file:../aerobeat-web-<name>` links. Clone the repos you need into one folder:

```bash
mkdir aerobeat && cd aerobeat
git clone git@github.com:AeroBeat-Workouts/aerobeat-web-assembly.git
git clone git@github.com:AeroBeat-Workouts/aerobeat-web-gameplay.git
# ...and every other aerobeat-web-* repo listed in aerobeat-web-assembly/package.json
```

Then install in each repo you touch:

```bash
cd aerobeat-web-gameplay && npm install
```

You need Node.js and npm. Browser tests need Playwright's Chromium (`npx playwright install chromium`).

## 3. Run the game locally

```bash
cd aerobeat-web-assembly
npm install
npm run dev         # Vite dev server on 127.0.0.1, serving index.html with <aero-game>
```

The camera needs a secure context, so use `localhost` or HTTPS.

## 4. Make the change

- Keep the change inside the repo that owns it. Do not reach into another package's files; import only its public exports.
- Keep JSDoc types complete. The checks reject `any`.
- Update the repo README when behaviour or the public API changes.

## 5. Test

In the repo you changed:

```bash
npm run check         # static rules
npm test              # check + unit tests
npm run test:browser  # if the repo has browser tests
```

If you changed a package the game uses, also run `npm test` in `aerobeat-web-assembly`. For server work, see [Testing Strategy](../architecture/testing.md).

## 6. Commit and open a pull request

- Use a short branch name such as `fix/flow-arrow-direction`.
- Write a commit message that says what changed and why.
- Open a pull request against `main`. Describe what you tested, and include a screenshot for visual changes.

The earlier Godot workflow (`setup_dev.py`, `.testbed/` projects, GodotEnv) is in the [archive](../archive/godot-era/guides/contributing_workflow.md).
