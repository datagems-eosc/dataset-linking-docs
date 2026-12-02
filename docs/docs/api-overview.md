# API Overview

The FastAPI application exposes interactive OpenAPI documentation at `/docs` and the raw schema at `/openapi.json` when the service is running. The application is configured with `root_path="/dl"`; deployments behind a reverse proxy may expose the API under a `/dl` prefix. Use the deployment's published base URL.

## Run the API locally

From the `dataset-linking` project root:

```bash
uv run uvicorn dl.fastapi_app:app --host 127.0.0.1 --port 8000
```

Open <http://127.0.0.1:8000/docs> for Swagger UI.

## Main endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Root or health response |
| `GET` | `/api/similarities` | Compute pairwise similarities |
| `GET` | `/api/similarity/single` | Return similarity for one pair |
| `GET` | `/api/report` | Build a report |
| `GET` | `/api/report/download` | Download a report JSON |
| `GET` | `/api/report/pair/download` | Download a report for one pair |
| `POST` | `/api/compare-links` | Compare selected `DataLinkingBase` links |
| `GET` | `/api/composites` | Build composite elements |
| `GET` | `/api/composites/download` | Download a MoMa-compatible composite export |
| `GET` | `/api/refine` | Refine one pair and return graph data |
| `GET` | `/api/refine/download` | Download a refinement report |
| `POST` | `/api/similarities/select` | Analyze selected profiles |
| `POST` | `/api/jobs/report` | Start an asynchronous report job |
| `POST` | `/api/jobs/refine` | Start an asynchronous refinement job |
| `GET` | `/api/jobs/{job_id}` | Poll job status |
| `GET` | `/api/jobs/{job_id}/result` | Retrieve a completed result |
| `GET` | `/api/jobs/{job_id}/download` | Download a completed result |
| `GET` | `/api/discover-and-compare` | Retrieve platform profiles and compare them |

The live `/docs` page is authoritative for parameter types and required fields. The endpoint set can evolve with the code.

## Asynchronous integration

For long-running processing, submit a report or refinement job. The service returns a job identifier and initial status, typically `queued`:

```text
POST /api/jobs/report
POST /api/jobs/refine
GET  /api/jobs/{job_id}
```

Poll the status endpoint until the job is `completed` or `failed`. A successful job-creation response means the job was accepted; it does not guarantee that background processing succeeded. Job state is currently held in process memory, so restarts and multiple independent workers do not share job state.

## Input modes

For local analysis, pass `folder` with a directory path that exists inside the Dataset Linking process/container. For DataGEMS API mode, omit `folder` where the endpoint supports platform retrieval. Refinement in platform mode takes two dataset identifiers (`d1` and `d2`); local refinement takes two filenames in the selected folder.

## Caching

Analysis endpoints that support it accept `force_refresh=true` to bypass cached reports, pairwise results, embeddings, and composite chunks. Check the live API schema for endpoint-specific support and whether the option belongs in query parameters or a JSON body.

## Authentication

The current FastAPI application does not define application-level authentication for its API routes. Protect externally reachable deployments at the infrastructure or reverse-proxy layer. DataGEMS service-to-service calls use the configured OAuth client credentials; these are service-side settings and should not be sent in individual analysis requests.
