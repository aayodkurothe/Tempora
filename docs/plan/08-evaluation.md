# 8. Evaluation plan

## Which benchmark: LongMemEval first

| | LongMemEval | LoCoMo |
|---|---|---|
| Fit with the claim | Has explicit **knowledge-update** and **temporal-reasoning** categories | Has a temporal category, but no category for knowledge updates |
| Timestamps | Session timestamps provided, which gives you transaction time for free | Session dates provided |
| Evidence labels | Labels for which sessions hold the evidence, which gives you retrieval recall (verify the field name) | Evidence dialogue IDs (verify) |
| Size | 500 questions (verify) | About 10 conversations in the public release (verify) |
| Caveats | Large haystacks per question, so ingestion is expensive | People have publicly disputed vendors' results on it. Some annotation noise. The license may be non-commercial (verify) |

**Start with LongMemEval_S.** Do LoCoMo only if you have time left after Phase 7.

What I believe about LongMemEval, all of which you should check against the official repo and paper (Wu et al., ICLR 2025):
- 500 questions in total, across single-session-user, single-session-assistant, single-session-preference, multi-session, knowledge-update and temporal-reasoning, plus abstention variants.
- I recall roughly 78 knowledge-update and 133 temporal-reasoning questions.
- The official scoring uses a GPT-4o judge.
- The license is MIT.
- Variants: `_S` (about 115k tokens per haystack), `_M` (much larger) and `oracle` (evidence sessions only).

## Subset

- All **knowledge-update** and **temporal-reasoning** questions.
- **10 per other category** as a control, so you can see where the engine loses.
- That's about 250 questions. Split them **20% dev** (weight tuning, prompt iteration) and **80% test** (reported once), stratified by category and with a fixed seed.

**Cost estimate (run it in Phase 0):**

```
unique_sessions   = |∪ haystack_session_ids over subset|
ingest_tokens     ≈ unique_sessions × avg_session_tokens × (1 + prompt_overhead)
ingest_cost       ≈ ingest_tokens × input_price + n_facts × output_tokens × output_price
qa_cost           ≈ n_questions × n_systems × (context_budget + answer) × reader_price
judge_cost        ≈ n_questions × n_systems × judge_tokens × judge_price
```

Measure the averages on 10 questions and extrapolate. If it's over budget, cut the control questions first, then use `oracle` sessions plus distractors.

## Systems compared

Every system uses the **same reader LLM, the same embedder and the same context-token budget** (for example 4k tokens of retrieved context). Matching the token budget, not just k, is what makes the comparison fair.

| ID | System | What it shows |
|---|---|---|
| B0 (optional) | Full context on `oracle` | An upper bound for the reader |
| B1 | Vector RAG over session or turn chunks | **The baseline** |
| S1 | Facts only, every fact appended, no conflict resolution | What extraction alone does |
| S2 | Facts with conflict resolution and slot history | **What resolution adds** (S2 − S1) |
| S3 | S2 plus episodes | The full engine. Gets back detail that extraction drops |

## Metrics

| Metric | How | Why |
|---|---|---|
| QA accuracy (overall and per category) | Official judge script. If you can't afford the official judge, use a cheaper one and report its agreement with 100 answers you label by hand | The headline number |
| Retrieval Recall@k | Share of questions where an evidence session (or a fact taken from it) is in the top k | Separates retrieval failures from reader failures |
| Conflict-decision accuracy | `eval/conflicts.jsonl`, confusion matrix | Measures the LLM component on its own |
| Share of decisions needing the LLM | From `conflict_log.method` | Cost and determinism story |
| Ingest cost | $ and tokens per question, cache hit rate | Shows you think about running costs |
| Latency | p50/p95 of `search_memory` (ms) and `add_memory` (s) | Whether it's usable in an agent loop |
| Storage | Facts per session, DB size | How compact the memory is |

## Running it

- Each run writes `eval/results/<run_id>/config.json`, containing the git SHA, models, weights, prompt version and seed.
- Answers go to `answers.jsonl` and scores to `scores.json`.
- Cache extraction separately from retrieval, so changing weights doesn't trigger new LLM calls.
- Run the test split **once** per system after tuning is frozen. Report the dev numbers separately if you show them.

## How to present results in the README

1. **One headline table:** rows are B1, S1, S2 and S3, columns are each category plus overall, with the best value in each column in bold.
2. **A grouped bar chart** of accuracy per category.
3. **The ablation story in three sentences:** what resolution adds, what episodes add, and where the engine still loses.
4. **A table of 3 failure cases:** question, expected answer, got, and root cause (extraction miss, predicate mismatch, retrieval miss, reader error).
5. **A cost and latency table.**
6. **A reproducibility box:** `make eval-small`, the git SHA, and links to the result folders.
7. **Caveats:** subset size, judge model, and that the results are not comparable to published leaderboard numbers unless you ran the full set.
