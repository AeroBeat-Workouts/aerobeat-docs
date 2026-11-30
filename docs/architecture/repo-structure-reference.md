# Repo Structure Reference

This page shows the folder layout shared by AeroBeat repos. There are two common shapes: a **browser package** (`aerobeat-web-*`) and a **server repo** (`aerobeat-bsgen-service` and its `aerobeat-vendor-*` repos).

The Godot-era layout (`.testbed/` projects, `addons.jsonc`, GodotEnv, six core lanes) is retired. It is kept in the archive: [Directory Structure Reference (Godot era)](../archive/godot-era/architecture/repo-structure-reference.md).

## Browser package (`aerobeat-web-*`)

Every web package is an npm package named `@aerobeat/web-<name>`. It is plain JavaScript (ES modules) with JSDoc types and no TypeScript build step.

```text
aerobeat-web-<name>/
├── src/
│   └── index.js        # The only public entry point
├── scripts/            # Validation and test scripts (node, Playwright)
├── fixtures/           # Recorded or synthetic test data
├── docs/decisions/     # Short decision records for this package
├── assets/             # Package-owned static files, if any
├── package.json        # "exports" lists the public surface
├── README.md           # Responsibility, public API, boundaries, validation
└── LICENSE           # MIT; LICENSE-ASSETS.md too if the repo has its own art
```

Rules every web package follows:

- **One public entry.** Other packages import only what `package.json` exports, usually `src/index.js`. A `check:imports` script fails if a consumer reaches into another package's files.
- **The README states what the package does not own.** Each README has a "Responsibility" section that lists both.
- **Validation is a script, not a framework.** `npm run check` runs static rules (JSDoc, import boundaries, component rules, console noise). `npm test` adds unit checks. `npm run test:browser` runs real Chromium through Playwright where a package needs a browser.
- **Sibling packages link locally.** Dependencies use `file:../aerobeat-web-<name>`, so a checkout of all repos side by side builds as one game.

### The assembly repo

`aerobeat-web-assembly` is larger because it composes everything:

```text
aerobeat-web-assembly/
├── src/                # <aero-game>, service wiring, iframe bridge, media lease, game setup
│   └── menu/           # The new 3D menu runtime (not yet in the live game)
├── assets/             # Environment photospheres and synced gameplay GLBs
├── design/             # Mockups and design review pages
├── scripts/            # Validators and browser checks
├── release/            # Release records
├── vite.*.config.js    # One Vite config per build (public game, phone tests, diagnostics)
├── index.html          # Development page
└── README.md           # Release history and the public API
```

Signed builds land in `dist-*` folders and frozen copies under `.tmp/`. `aerobeat-website` publishes a chosen build.

## Server repo (`aerobeat-bsgen-service`)

```text
aerobeat-bsgen-service/
├── src/
│   ├── domain/         # Cache identity, admission and tiers, accounts, errors; no I/O
│   ├── seams/          # Vendor interfaces: storage, queue, compute, provider, accounts
│   ├── local/          # Filesystem/JSON implementations of every seam (tests, laptops)
│   ├── providers/      # Song sources: BeatSaver, BeatSaver corpus mirror, uploads
│   ├── pipeline/       # Generate, extract audio, convert, gate, manifest
│   ├── api/            # One HTTP handler, shared by Lambda and the dev server
│   └── client/         # Reference assembly of generated charts
├── scripts/            # worker.js, serve.js, precompute.js, stress.js, check-seams.js
├── ops/                # GPU worker host setup
├── docs/               # AWS seam notes, stress results, AWS access setup
└── test/
```

`npm run check` includes `check-seams.js`. It fails if any file under `src/` imports a vendor SDK.

## Server vendor repo (`aerobeat-vendor-*`)

```text
aerobeat-vendor-<provider>/
├── src/index.js        # Implements one or more seams from aerobeat-bsgen-service
├── ops/                # Deploy or host-setup scripts, if the vendor needs them
├── scripts/            # Test runners
├── test/               # Runs the shared seam contract against this implementation
└── README.md
```

`aerobeat-vendor-aws` is the composition point: `src/lambda.js` builds the deployed API from the service, the AWS stores, Cognito and Stripe.

## Browser account repos

`aerobeat-web-api` and `aerobeat-web-vendor-cognito` follow the browser package shape. They add a `testpage/` folder: a manual sign-in page served at `http://localhost:5173`.
