# Refinement Graph Output

Refining a pair of datasets produces a PGJSON-style graph represented by `nodes` and `edges`. The graph is built centrally by `build_graph_json(...)` in `dl/refine.py` and is shared by the Flask and FastAPI applications.

## Node types

Core node labels include:

- `BasicDLElement`
- `PropertyComparison`
- `TextEvidence`
- `sc:Dataset`

When corresponding file or table objects exist in both profiles, the graph can also include:

- `FileObjectLinkingElement`
- `FileObjectComparison`
- `cr:FileObject`

## Edge labels

The core edge labels are:

- `HAS_TARGET`
- `HAS_COMPARISON`
- `HAS_EVIDENCE`
- `HAS_DETAIL`
- `distribution`

The file-object detail block is created only when file or table names match after normalization. Generic sample overlap alone does not create file-object evidence.

## Example shape

```json
{
  "nodes": [],
  "edges": []
}
```

Use the graph returned by a refinement endpoint or an asynchronous refinement job. The `/api/composites/download` endpoint provides a PGJSON-compatible export with typed dataset and composite elements, `nodes`, `edges`, an `ai_summary`, and the complete original analysis under `analysis`.

The downloadable composite export is designed to preserve analysis information for downstream consumption. A downstream graph-registration/import contract is deployment-specific and should be coordinated with the consuming component.
