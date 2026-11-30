# Testing Strategy

AeroBeat tests what an athlete would actually hit. A real browser runs the real build. Real Beat Saber maps go through the real converter. The service runs on real or emulated AWS stores. A green unit test is not enough to call something done.

The Godot-era strategy (GUT, `.testbed/` projects, CI coverage gates) is retired. It is kept in the [archive](../archive/godot-era/architecture/testing.md).

## Levels

| Level | What it checks | Tools |
| :--- | :--- | :--- |
| **Static checks** | JSDoc types with no `any`, public-import boundaries, web component rules, no stray console output. | `npm run check` in every web package |
| **Unit** | Pure logic: conversion rules, scoring, calibration math, admission rules. | `node` test scripts; no framework |
| **Browser** | Real Chromium through Playwright: rendering pixels, IndexedDB, Workers, iframe embedding, camera fixtures. | `npm run test:browser` |
| **Signed build** | The exact build that would ship, played through its own controls. | `aerobeat-web-assembly` scripts such as `test:movement-replay` and `test:bomb-core` |
| **End to end** | Real maps through real intake and conversion; the service API on real pipeline code and AWS stores. | `aerobeat-e2e-testing` |
| **Human playtest** | A person playing on a phone or PC with a real camera. | Derrick's playtests |

## Web packages

Each `aerobeat-web-*` repo follows the same commands:

```bash
npm run check         # static rules
npm test              # check + unit
npm run test:browser  # real Chromium, where the package needs a browser
```

Test data lives in `fixtures/`. Recorded movement and synthetic pose replays let gameplay and input tests run without a camera. Synthetic fixtures prove code paths. They do not replace a physical camera test.

## The game build

`aerobeat-web-assembly` runs the widest suite:

- `npm test`: static checks plus about fifty validators for wiring, settings, assets and release rules.
- `npm run test:browser`: pixel checks, cross-origin iframe checks, phone-sized layouts and performance probes.
- After a clean signed build: focused checks for the current release, for example `npm run test:bomb-core` or `npm run test:disk-recording`.

A release is published only after its signed build passes and the public site serves byte-identical files.

## Server

```bash
cd aerobeat-bsgen-service && npm run check   # seam guard + unit tests, no network or GPU
cd aerobeat-vendor-aws && npm test            # seam contract against S3/DynamoDB emulators
cd aerobeat-e2e-testing && npm test           # real BeatSaver archives through real intake/conversion
```

- **Seam contract:** the local stores in `aerobeat-bsgen-service/src/local/` define the contract. Each vendor implementation must pass the same tests.
- **Seam guard:** `check-seams.js` fails if any service source file imports a vendor SDK.
- **Acceptance gate:** generated packages must pass `inspectBeatSaverArchive` and the real converter. A JSON shape check once passed an archive that intake then rejected, so shape checks are not accepted as proof.
- **Fixtures are fetched, not committed:** BeatSaver archives contain third-party audio, so tests download them by map id into a git-ignored cache.

## Accounts

- `aerobeat-web-api`: `npm test` with fakes, and `npm run test:browser` against the real hosted sign-in page and the live API with a throwaway athlete.
- After each deploy, live checks cover the free allowance, admin tier changes, signed Stripe events and refusal of forged events.

## Not covered yet

- Load and concurrency tests of the deployed API.
- Queue behaviour across tiers under load.
- GPU workers on AWS (not deployed yet).
