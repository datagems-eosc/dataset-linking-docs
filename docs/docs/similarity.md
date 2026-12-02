# Similarity and Composite Links

## Pairwise scoring

The similarity engine compares dataset profiles using three metadata dimensions:

| Dimension | Default requested weight | When it contributes |
|---|---:|---|
| Keywords | `0.6` | When at least one profile has keywords |
| Description | `0.3` | When both profiles have usable descriptions |
| Headline | `0.1` | When both profiles have usable headline text |

If the supplied weights do not sum to `1.0`, they are normalized. For each dataset pair, dimensions that cannot be compared are excluded and the remaining weights are renormalized. The report includes `field_usage` and `effective_weights` so consumers can see which dimensions contributed to that score.

The pairwise output includes `keywords_similarity`, `description_similarity`, `headline_similarity`, and `combined_similarity`. Keyword matching defaults to Jaccard similarity; where supported, `keyword_method` can select `sbert`. Embedding models are loaded only when needed.

A similarity threshold (`th`) is expressed as a percentage from `0` to `100` in the API integration described by the project. The threshold controls which pair links are considered in downstream link/composite workflows. It does not change the underlying score calculation.

## Description chunk evidence

Description chunk matching is optional because it can add cost on large runs. Standard pairwise analysis does not compute large chunk evidence by default. Pair reports and refinement can compute evidence on demand; relevant API endpoints expose `include_chunks`.

During composite construction, up to ten deduplicated candidate chunks per original profile are considered. Evidence is bounded to avoid unmanageable combinations, and the strongest multi-profile chunk matches are returned as explanations. Chunk evidence helps explain a composite; it is distinct from the final recursive group score.

## Comparing existing links

The `/api/compare-links` endpoint and Flask comparison interface compare `DataLinkingBase` links. Results can include relation similarity, shared profiles, shared profile files or columns, shared keywords, keyword overlap, metric similarity, effective link weights, and refinement overlap where those details are available.

## Composite construction

Composite building has three conceptual stages:

1. Filter base links using the requested base similarity threshold.
2. Group compatible profiles through the recursive link hierarchy.
3. Return terminal groups as `CompositeDataLinkingElement` objects with aggregate metrics and explanatory evidence.

The project distinguishes several values: `composite_coherence` represents the final recursive group score; `chunk_similarity` and `chunk_similarity_avg` describe text evidence; `keyword_similarity` summarizes keyword overlap across internal profile links. `multi_profile_chunk_matches` contains strong one-chunk-per-profile evidence groups.

For dense inputs with more than 1,000 base links, the implementation switches from recursive clique enumeration to bounded connected-component processing. Large composites use bounded evidence search to control combinatorial growth. These choices affect how candidate groups and explanations are generated; consult the README and source for current implementation limits.
