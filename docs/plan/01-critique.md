# 1. Critique

## What's strong

- **The problem is real and you can measure it.** "Knowledge update" and "temporal reasoning" are named question categories in LongMemEval. Your differentiator maps onto an existing metric, which is rare for a portfolio project.
- **The stack is small.** A single SQLite file with vectors and FTS5, plus MCP, has no infrastructure to run. Anyone can clone it and reproduce your results.

## What's weak or vague

- **The idea isn't new, so say so.** Zep/Graphiti already uses a bi-temporal knowledge graph that invalidates old edges. Mem0 already has an ADD/UPDATE/DELETE/NOOP step for incoming facts. Your project's value isn't the idea. It's a small single-file implementation with an honest ablation study. Put a "how this differs from Zep / Mem0" section in the README (`docs/comparison.md`), or a reviewer who knows the field will write the project off.
- **"Replaces, refines or contradicts" isn't defined.** Most conflicts are really a cardinality question. `lives_in` has one value at a time, while `likes` can have many. Without a registry of predicates and their cardinality, the LLM is guessing. See [04-core-algorithms.md](04-core-algorithms.md).
- **The "valid time" of a fact is under-specified.** Chat rarely states dates. Resolve relative times ("last month") against the session timestamp, store how precise the date is (`day`, `month`, `year` or `unknown`), and fall back to `valid_from = session date`.

## What's over-scoped

- **Decay and forgetting.** The benchmark rewards remembering old details, so decay will probably *lower* your score. In the MVP, decay should only adjust ranking. Never delete facts automatically.

## Biggest technical risks

| Risk | Why it hurts | Mitigation |
|---|---|---|
| **Predicates don't line up** | If extraction writes `lives_in`, `resides_in` and `moved_to` for the same thing, the conflict check never finds the earlier fact, and the temporal story quietly fails. | Use a closed list of about 25 predicates for the MVP. Fall back to vector similarity only for `other`. |
| **Extraction loses detail** | LongMemEval asks about small details and about what the *assistant* said. A store of facts about the user will lose those to plain chunk-based RAG. | Keep raw episodes indexed as well, and retrieve facts plus their source text. |
| **Accuracy of LLM conflict decisions** | A wrong SUPERSEDE silently destroys a correct current fact. | Settle conflicts with rules first. Build a hand-labelled set of 40+ conflict pairs and report a confusion matrix. |
| **Benchmark cost and runtime** | In LongMemEval_S every question has its own haystack of roughly 115k tokens (verify). Running LLM extraction over all 500 haystacks means tens of millions of input tokens. | Use a subset. Cache extraction by a hash of each session's content, since haystacks may share sessions (verify). Get a cost estimate in Phase 0 before committing. |

## Expectation to set now

You will probably **win on knowledge-update and temporal-reasoning** questions and may **lose on single-session detail** questions. Reporting that honestly is a strength, not a weakness.
