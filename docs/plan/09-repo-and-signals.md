# 9. Repo structure and recruiter signals

## Repo structure

```
tempora/
├── src/tempora/
│   ├── __init__.py
│   ├── schema.sql
│   ├── store.py            # bi-temporal storage, transactions, FTS/vec sync
│   ├── embed.py            # local embedding model + cache
│   ├── llm.py              # complete_json(prompt, schema); hosted or Ollama
│   ├── extract.py          # session -> candidate facts (cached)
│   ├── prompts/
│   │   └── extract_v1.md
│   ├── predicates.yaml     # name, cardinality, half_life_days, description
│   ├── resolve.py          # rules-first conflict resolution + LLM fallback
│   ├── retrieve.py         # hybrid search, RRF, rerank, slot history
│   └── server.py           # FastMCP entrypoint (4 tools)
├── baselines/
│   └── vector_rag.py
├── eval/
│   ├── longmemeval_runner.py
│   ├── split.py
│   ├── judge.py
│   ├── conflicts.jsonl     # hand-labelled conflict pairs
│   ├── conflicts.py        # confusion matrix
│   └── results/<run_id>/{config.json, answers.jsonl, scores.json}
├── tests/
│   ├── test_temporal.py    # Pune -> Bangalore -> Mumbai -> correction
│   ├── test_resolve_rules.py
│   └── test_retrieve.py
├── notebooks/
│   ├── 00_recon.ipynb
│   └── 01_analysis.ipynb
├── docs/
│   ├── architecture.md
│   ├── comparison.md       # vs Zep/Graphiti, Mem0
│   └── plan/               # this plan
├── Makefile                # test | serve | eval-small | eval-full | demo
├── pyproject.toml          # uv-managed, Python 3.11+
└── README.md
```

## Top 3 things that will make a recruiter take it seriously

### 1. An honest ablation with results per category
Write something like: "Conflict resolution adds +X points on knowledge-update, costs −Y on single-session-assistant, and here's why." Admitting where you lose shows judgement, which most portfolio projects don't. Put the B1/S1/S2/S3 table near the top of the README, not at the bottom.

### 2. Measuring the LLM component on its own
Show the labelled conflict set, its confusion matrix, and the share of decisions settled by rules versus the LLM. This shows you know how to evaluate a non-deterministic component, not just wrap an API. It's exactly what AI engineering interviews ask about.

### 3. A one-command reproduction and a 60-second MCP demo
- `make eval-small` reruns on cached extractions.
- A short clip shows an agent in Claude Desktop or MCP Inspector answering "Where do I live?" with "Bangalore", then calling `get_fact_history` to show the Pune interval.

Reviewers spend about two minutes on a repo, and that clip is what they'll remember.

## Smaller signals that add up

- A README opening of three sentences: the problem, the approach, the headline number.
- `docs/comparison.md` naming Zep/Graphiti and Mem0 honestly.
- A `config.json` in every results folder, so every number traces back to a git SHA.
- A short blog post explaining valid time versus transaction time with the Pune example. Teaching a concept is a strong signal.
