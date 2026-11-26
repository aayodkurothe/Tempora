# Tempora: Temporal Memory Engine. Design and Plan

Tempora is a memory engine for AI agents. It stores each fact with two times: when it was true (valid time) and when the system recorded it (transaction time). New facts are resolved against existing ones instead of piling up, and the engine is exposed as an MCP server.

## Assumptions

The constraints were left blank, so this plan assumes:

- **8 h/week for 10 weeks (~80 h)**
- **Minimal API budget**
- **A cheap hosted LLM for extraction and conflict checks**, with an Ollama fallback
- **Local embeddings**, for example a 384-dimension sentence-transformers model

If any of these change, adjust [07-phased-plan.md](07-phased-plan.md) first.

## Sections

| # | File | What it covers |
|---|---|---|
| 1 | [01-critique.md](01-critique.md) | Strengths, vague parts, over-scope, technical risks |
| 2 | [02-architecture.md](02-architecture.md) | Components and data flow, from ingest to MCP |
| 3 | [03-data-model.md](03-data-model.md) | SQLite schema and the Pune → Bangalore walkthrough |
| 4 | [04-core-algorithms.md](04-core-algorithms.md) | Extraction, conflict check, hybrid retrieval, decay |
| 5 | [05-mcp-api.md](05-mcp-api.md) | MCP tools with input and output schemas |
| 6 | [06-mvp.md](06-mvp.md) | What's in, what's out, and the "done when" checklist |
| 7 | [07-phased-plan.md](07-phased-plan.md) | Phases, tasks, deliverables and hours |
| 8 | [08-evaluation.md](08-evaluation.md) | Benchmark choice, subset, baseline, metrics, reporting |
| 9 | [09-repo-and-signals.md](09-repo-and-signals.md) | Repo layout and what makes recruiters take it seriously |

## Facts to verify before relying on them

- LongMemEval's question counts per category, its license, its judge model and its scoring script.
- LoCoMo's size and license.
- `sqlite-vec` is pre-1.0. Check its filter and metadata column support and its Python wheels.
- The `mcp` Python SDK version and its support for structured tool output.
