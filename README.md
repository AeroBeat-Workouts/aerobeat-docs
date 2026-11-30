# aerobeat-docs
Public design and technical documentation in `mkdocs` format for AeroBeat, the browser fitness rhythm game at https://www.aerobeat-workouts.com.

Start with `docs/architecture/status-2026-11.md` for what exists today. Documents from the earlier Godot prototype live in `docs/archive/godot-era/`.

## Local Development

To run this documentation site locally, you will need [Python](https://www.python.org/downloads/) installed.

### Quick Start (Windows)

We have included a helper script that automatically sets up the virtual environment, installs dependencies, creates any missing Godot-era API placeholder pages (under `docs/archive/godot-era/api/`), and launches the server.

```powershell
./serve.ps1
```

### Verified Quick Start (Linux)

From the repo root, run:

```bash
./serve.sh
```

Then open `http://127.0.0.1:8000/aerobeat-docs/`.

What `serve.sh` does for you:
- reuses or creates `venv`
- installs `requirements.txt`
- generates any missing Godot-era API placeholder pages
- starts the local MkDocs server

To use a different port:

```bash
./serve.sh --dev-addr 127.0.0.1:8001
```

### Manual Setup

If you prefer to run commands manually:

1.  **Create a virtual environment:**
    ```bash
    python3 -m venv venv
    ```

2.  **Activate the environment:**
    *   Windows: `.\venv\Scripts\activate`
    *   Mac/Linux: `source venv/bin/activate`

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Ensure placeholder API docs exist:**
    ```bash
    python scripts/create_placeholders.py
    ```

5.  **Run the server:**
    ```bash
    mkdocs serve
    ```

The site will be available at `http://127.0.0.1:8000/aerobeat-docs/`.

## Deployment

This repository uses **GitHub Actions** to automatically build and publish the documentation.

1.  **Make Changes:** Edit the markdown files or configuration in the `main` branch.
2.  **Push:** Commit and push your changes to GitHub.
3.  **Auto-Publish:** The "Publish Docs" workflow will automatically run, build the site, and deploy it to the `gh-pages` branch.

The live site is available at: https://aerobeat-workouts.github.io/aerobeat-docs/

There are no repo templates for the web (`aerobeat-web-*`) or server repos; copy the layout of an existing repo (see `docs/architecture/repo-structure-reference.md`).

## Checking the build

`mkdocs build --strict` must pass before pushing. It fails on broken links between pages.

## License

The code and configuration in this repo (mkdocs config, scripts, workflows) are MIT. The documentation prose is CC BY-NC 4.0: free to share and adapt for non-commercial use, with credit. Both are Copyright (c) 2026 Gambit Games LLC; see [LICENSE](LICENSE) and the [Licensing Overview](docs/licensing/index.md).

AeroBeat, the AeroBeat logo and AeroBeat art are trademarks of Gambit Games LLC. The open-source license covers the code only and grants no right to use the AeroBeat name or branding; forks must use a different name.
