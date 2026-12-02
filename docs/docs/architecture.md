# Service Architecture

Dataset Linking is a Python application with two user-facing components: a Flask web interface for interactive work and a FastAPI service for integrations. Both use the same analysis modules.

## Components

| Component | Responsibility |
|---|---|
| `dl/flask_app.py` | Browser interface for pairwise analysis, refinement, link comparison, and composite construction |
| `dl/fastapi_app.py` | REST endpoints, report generation, asynchronous jobs, and downloadable results |
| `dl/similarity.py` | Profile loading, similarity scoring, embedding use, and caches |
| `dl/reports.py` | Builds report structures from pairwise results |
| `dl/refine.py` | Examines a selected pair and creates PGJSON-style graph data |
| `dl/link_comparison.py` | Compares `DataLinkingBase` links and builds composites |

## Data sources

The service supports two input modes:

1. **Local profile folder.** The service reads JSON profiles from a directory visible to the process. This mode is useful for local runs and deployments with a shared volume.
2. **DataGEMS API.** The service retrieves profiles through its configured platform endpoints. API mode requires service-side endpoint and OAuth client configuration.

Local profile JSON may be a raw dataset object or, for report workflows, an object nested under `dataset`. When local profiles are also used for refinement, raw top-level dataset objects are the safest format.

## Analysis flow

A report request loads profiles, computes pairwise similarities, and packages results in a report. A refinement request selects two profiles and inspects additional structural and textual information. Link comparison and composite requests use pairwise links to examine shared profile properties and combine related datasets into higher-level elements.

For long-running reports and refinement, the API can start a background job and return a `job_id`. The caller can poll the job status and retrieve the result after completion.

## External dependencies and runtime data

Text embeddings are loaded lazily. The documented models are `all-MiniLM-L6-v2` (primarily for headline scoring) and `all-mpnet-base-v2` (primarily for descriptions and chunk evidence). Initial model setup can make the first analysis slower.

The service uses caches for reports, pairwise results, embeddings, and composite evidence. In API mode, `DATA_LINKING_CACHE_DIR` takes precedence; otherwise a mounted `/s3/cache` is used when available, with a local `data/cache` fallback. Local-folder mode keeps cache data close to the selected folder.

DataGEMS API calls use OAuth client credentials. Configure `OIDC_CLIENT_ID` and `OIDC_CLIENT_SECRET` in the process environment or a local ignored `.env` file. Never commit secrets.
