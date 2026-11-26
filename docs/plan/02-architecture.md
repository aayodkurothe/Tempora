# 2. Architecture

## Data flow

```
            ┌────────────── MCP server (FastMCP, stdio) ──────────────┐
 agent ───► │ add_memory │ search_memory │ get_fact_history │ forget  │
            └─────┬──────────────┬───────────────────────────────────┘
                  │              │
   (1) INGEST     ▼              │  (5) RETRIEVE
  ┌──────────────────────┐       │  ┌─────────────────────────────────────┐
  │ Episode store        │       │  │ query ─► embed ─► vec KNN (facts+eps)│
  │ raw turns + session  │       └─►│        └─► FTS5 BM25 (facts+eps)    │
  │ timestamp            │          │ validity filter (as_of / current)   │
  └─────────┬────────────┘          │ RRF fuse ─► rerank: rel+rec+imp     │
            ▼                       │ attach slot history ─► JSON result  │
  (2) EXTRACT (LLM, JSON schema,    └─────────────────────────────────────┘
      cached by sha256(session))                      ▲
  candidate facts: (subj, pred∈vocab, obj,            │
   valid_from, precision, importance, evidence)       │
            ▼                                         │
  (3) RESOLVE                                         │
  entity alias lookup ─► slot lookup (subj,pred)      │
  ─► rules (cardinality, time order) ─► LLM only      │
     if ambiguous ─► decision + conflict_log          │
            ▼                                         │
  (4) STORE (single SQLite txn)  ─────────────────────┘
  facts (bi-temporal rows) │ fact_vec (sqlite-vec) │ facts_fts (FTS5)
  episodes │ ep_vec │ ep_fts │ entities │ predicates │ conflict_log
```

## Components

| Module | Responsibility | Depends on |
|---|---|---|
| `store.py` | Schema, migrations, transactions, bi-temporal helpers (`supersede`, `as_of`, `close_tx`) | sqlite3, sqlite-vec |
| `embed.py` | Local embedding model with batch encoding and an embedding cache | sentence-transformers |
| `extract.py` | Session → candidate facts. Structured LLM output, relative-date resolution, extraction cache | LLM client, `predicates.yaml` |
| `resolve.py` | Candidate fact → decision. Rules first, LLM fallback, writes `conflict_log` | store, LLM client |
| `retrieve.py` | Hybrid search, validity filter, RRF, rerank, slot history | store, embed |
| `server.py` | FastMCP tools that wrap the modules above | `mcp` SDK |

## Design decisions

1. **Ingestion is synchronous.** `add_memory` returns once facts are stored. No queues or workers in the MVP.
2. **One SQLite file per namespace.** The benchmark uses one file per question, which makes isolation simple and lets runs go in parallel.
3. **Validity is a filter, not a score.** Facts that are no longer true never compete with current ones on similarity. History appears only through `as_of` or slot history. This is the most important decision in the design.
4. **Each stage runs in one transaction.** Extraction can fail or be retried without leaving half-written facts behind.
5. **Facts and episodes are both kept.** Facts give clean, current answers. Episodes give the detail that extraction drops.
6. **The LLM is behind one interface** (`complete_json(prompt, schema) -> dict`), so you can switch between hosted models and Ollama with a config flag.
