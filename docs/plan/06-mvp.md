# 6. MVP definition

## In scope

- One user, with one SQLite file per namespace.
- Episode store plus fact store, with valid time and transaction time.
- A closed list of about 25 predicates, each with its cardinality and half-life (`predicates.yaml`).
- An entity alias table for simple normalisation (Bengaluru → Bangalore).
- Session-level LLM extraction with structured output and a content-hash cache.
- Rules-first conflict resolution with 7 decisions and an LLM fallback for `other`.
- Hybrid retrieval: sqlite-vec plus FTS5, RRF, a weighted rerank, and slot history.
- The 4 MCP tools: `add_memory`, `search_memory`, `get_fact_history` and `forget`.
- A subset evaluation on LongMemEval_S, with one baseline and two ablations.

## Explicitly out of scope (v2)

| Feature | Why it waits |
|---|---|
| Graph traversal, multi-hop entity resolution | Needs entity linking that's good enough first. Large effort for an uncertain gain |
| Open predicate vocabulary | Brings back the risk that predicates don't line up |
| Summarising or consolidating episodes | Doesn't feed the headline metric |
| Detecting the time intent of a query | Slot history covers most of it |
| Automatic forgetting and consolidation | Probably lowers the benchmark score. Needs its own evaluation |
| Async ingestion, queues | Not needed at this scale |
| Multi-tenant auth, HTTP transport | Not what the portfolio is about |
| LongMemEval_M, LoCoMo | Cost and time. LoCoMo only if time is left over |
| Web UI | A demo video in the README is enough |

## Done when

- [ ] `pytest tests/test_temporal.py` passes the Pune → Bangalore → Mumbai → correction scenario for all three query types: current, valid time at a date, and transaction time at a date.
- [ ] `pytest tests/test_resolve_rules.py` has at least one test for each of the 7 decisions.
- [ ] `eval/conflicts.jsonl` holds at least 40 hand-labelled conflict pairs. `python -m eval.conflicts` prints a confusion matrix and accuracy.
- [ ] All 4 tools can be called from MCP Inspector or Claude Desktop, and a 60-second screen recording is linked in the README.
- [ ] `make eval-small` reproduces the headline table from cached extractions in under 15 minutes. The only API calls are to the judge.
- [ ] The README shows accuracy per category for B1, S1, S2 and S3, plus cost and latency (see [08-evaluation.md](08-evaluation.md)).
- [ ] `docs/comparison.md` explains how this differs from Zep/Graphiti and Mem0, in under one page.
- [ ] A fresh clone gets from `uv sync` to `make test` passing with no manual steps.
