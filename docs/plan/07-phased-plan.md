# 7. Phased plan

Budget assumption: **8 h/week for 10 weeks, about 80 h in total.**

| Phase | Goal | Tasks | Deliverable | Est. |
|---|---|---|---|---|
| 0 | Check the risky assumptions | Load LongMemEval_S and print the category counts. Check how many sessions are shared between haystacks. Run the official eval script on dummy answers. Confirm sqlite-vec loads in your Python. Extract 3 real sessions with your chosen LLM and time and price them | `notebooks/00_recon.ipynb` and a one-paragraph cost projection | 5 h (wk 1) |
| 1 | Storage layer | `schema.sql`, migrations, FTS triggers, bi-temporal helpers (`insert_fact`, `supersede`, `refine`, `query_current`, `query_valid_at`, `query_tx_at`), temporal unit tests | `store.py` with passing `test_temporal.py` | 10 h (wk 1–2) |
| 2 | Extraction | `predicates.yaml`, prompt v1 with examples, JSON schema, relative-date resolver, alias normalisation, extraction cache. Check 20 sessions by hand and write down the failure types | `extract.py` and `notes/extraction_errors.md` | 12 h (wk 3–4) |
| 3 | Conflict resolution | Rules engine for the 7 decisions, LLM fallback, `conflict_log`. Hand-label at least 40 conflict pairs and build a confusion-matrix script | `resolve.py`, `eval/conflicts.jsonl` and the matrix | 12 h (wk 4–5) |
| 4 | Retrieval and baseline | Embedding module, vec and FTS candidates, RRF, weighted rerank, slot history. A plain chunk-RAG baseline with the same embedder | `retrieve.py` and `baselines/vector_rag.py` | 10 h (wk 6) |
| 5 | MCP server | The 4 FastMCP tools with Pydantic models and descriptions written for agents. Test with MCP Inspector. Record the demo | `server.py` and the demo GIF/video | 6 h (wk 7) |
| 6 | Evaluation | Runner, dev/test split, weight grid search on dev, runs for B1/S1/S2/S3, cost and latency logging, failure analysis | `eval/results/<run_id>/` and plots | 17 h (wk 7–9) |
| 7 | Polish | README with the results table, architecture diagram, `docs/comparison.md`, a short blog post or LinkedIn write-up | Public repo and writeup | 8 h (wk 10) |
| | | | **Total** | **80 h** |

## If you have less time

| Budget | Cut |
|---|---|
| About 60 h | The weight grid search (keep the defaults) and the S1 ablation. Phase 7 shrinks to 4 h |
| About 45 h | Also the LLM conflict fallback (anything outside the predicate list just gets ADD) and episode retrieval (S3). Evaluate on knowledge-update questions only |
| Never cut | Phases 0, 1 and 3 and the core of Phase 6. They're what make the project credible |

## Checkpoints

- **End of week 1:** if the Phase 0 cost estimate is over budget, shrink the subset or switch to a local model **before** writing extraction code.
- **End of week 5:** if conflict-decision accuracy is below about 80% on your labelled set, spend week 6 on extraction and predicates rather than retrieval. Retrieval tuning can't fix bad facts.
- **End of week 8:** freeze features. From here on, only evaluation and writing.
