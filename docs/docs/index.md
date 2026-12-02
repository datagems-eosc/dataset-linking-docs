# DataGEMS Dataset Linking

Dataset Linking is a service for finding and explaining semantic relationships between dataset profiles. It provides an interactive Flask application and a FastAPI interface for programmatic analysis.

The service compares dataset metadata, supports detailed refinement of selected pairs, and can build composite links for groups of related datasets. Refinement results can include a PGJSON-style graph with comparison details and supporting evidence.

## What you can do

- Run pairwise similarity analysis on local Croissant-like JSON profiles or profiles retrieved from the configured DataGEMS API.
- Inspect keyword, description, headline, and combined similarity scores.
- Refine a selected dataset pair using profile fields, file objects, tabular structures, text evidence, and shared resources.
- Compare existing `DataLinkingBase` links and build multi-profile composites.
- Use synchronous API calls or asynchronous report and refinement jobs.

## Start here

- [Architecture](architecture.md) explains the service components and the analysis flow.
- [API overview](api-overview.md) lists the main endpoints and integration patterns.
- [Similarity and composites](similarity.md) documents scoring and composite construction.
- [Graph output](graph-output.md) explains refinement graphs.
- [Onboarding](onboarding.md) gives local setup and first-run instructions.

The code repository is [datagems-eosc/dataset-linking](https://github.com/datagems-eosc/dataset-linking). For a complete and current endpoint schema, run the service and open its interactive [FastAPI documentation](http://127.0.0.1:8000/docs).
