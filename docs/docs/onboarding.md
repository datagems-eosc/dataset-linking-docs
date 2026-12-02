# Onboarding

This guide starts the Dataset Linking UI and API on a local machine. The documented setup uses Python 3.12 and `uv` for dependency management.

## Requirements

- Git
- `uv`
- Python 3.12, installed and managed by `uv`
- Internet access for dependencies and initial model downloads

## Install

```bash
uv python install 3.12
git clone https://github.com/datagems-eosc/dataset-linking.git
cd dataset-linking
uv sync --python 3.12 --locked
```

## Start the Flask interface

```bash
uv run flask --app dl.flask_app run
```

Open <http://127.0.0.1:5000>. Enter `demo_profiles` as the folder for the included synthetic examples. Leave the terminal running while you use the UI.

The UI supports pairwise analysis, report downloads, refinement of a selected pair, graph output, link comparison, and composite construction.

## Start the FastAPI service

Open a second terminal in the project directory and run:

```bash
uv run uvicorn dl.fastapi_app:app --host 127.0.0.1 --port 8000
```

Open <http://127.0.0.1:8000/docs> for interactive API documentation. The Flask application and API can run at the same time. Stop either process with `Ctrl+C` in its terminal.

## Use your own profiles

Local analysis expects a directory of JSON dataset profiles. Profiles can be raw Croissant dataset objects or, for report workflows, wrapped as `{ "dataset": { ... } }`. For local refinement, use raw profile objects at the top level. Include usable `keywords`, `description`, and/or `headline` fields for meaningful similarity results.

```text
Profiles/
├── dataset1.json
├── dataset2.json
└── dataset3.json
```

In the UI, select the directory. In API requests, provide a `folder` path visible inside the Dataset Linking process/container. A path on the caller's machine is not automatically visible to a separately deployed service.

## DataGEMS API mode

API mode retrieves profiles using the configured DataGEMS endpoints. The service requires OAuth client credentials. Ask the platform team for approved local development credentials and follow the repository's `scripts/setup_local_auth.py` flow; do not commit `.env` or share secrets in documentation, source code, email, or chat.

## Troubleshooting

- **First run is slow:** embedding models may be downloaded or initialized the first time they are needed.
- **Cannot connect to the UI/API:** confirm the process is still running and check the URL and port (`5000` for Flask, `8000` for FastAPI).
- **Folder not found:** ensure the path is valid from the Dataset Linking runtime's perspective.
- **No useful similarity evidence:** inspect profile metadata and provide comparable fields such as keywords, description, or headline.
- **Dependency installation fails:** verify that you are in the cloned project root and that `pyproject.toml` and `uv.lock` are present.
