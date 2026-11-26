# 4. Core algorithms

## (a) Fact extraction

**Approach**
- Run one LLM call **per session**, not per message. The session gives the model context, and it's the right unit for caching.
- Use structured output (a JSON schema) so the code never has to parse free text.
- Cache by `(sha256(session_text), model, prompt_version)`. Re-running the benchmark should then cost nothing.

**The prompt includes**
1. The session date: "Today is 2025-06-02. Resolve relative dates against it."
2. The predicate list from `predicates.yaml`, with one line describing each.
3. Rules:
   - Extract only facts that are stated or clearly implied about real people or things.
   - Skip hypotheticals, questions and jokes.
   - Use `other` only when no predicate fits.
4. 4–6 worked examples, including:
   - a relative date ("last month")
   - a hypothetical that should *not* be extracted ("if I moved to Delhi…")
   - a past-tense fact ("I used to work at Infosys")
   - an explicit correction ("actually it was April")

**Output schema**

```json
{
  "facts": [{
    "subject": "user",
    "predicate": "lives_in",
    "object": "Bangalore",
    "statement": "User lives in Bangalore",
    "valid_from": "2025-05",
    "valid_to": null,
    "time_precision": "month",
    "importance": 4,
    "confidence": 0.9,
    "evidence_turn_ids": [3]
  }]
}
```

**Starter predicate list (~25 predicates)**

| Can only have one value | Can have many values |
|---|---|
| `lives_in`, `works_at`, `job_title`, `relationship_status`, `studies_at`, `age`, `primary_language` | `likes`, `dislikes`, `owns`, `has_pet`, `knows_person`, `visited`, `plans_to`, `uses_tool`, `health_condition`, `hobby`, `goal`, `allergy`, `other` |

If `other` shows up in more than 15% of facts during development, add predicates.

**Pseudocode**

```python
def extract(session) -> list[Candidate]:
    key = (sha256(session.text), MODEL, PROMPT_VERSION)
    if (hit := cache.get(key)): return parse(hit)
    out = llm.complete_json(render_prompt(session, PREDICATES), schema=FACTS_SCHEMA)
    cache.put(key, out)
    return [normalise(c, session.occurred_at) for c in out["facts"]]   # alias map, date parse
```

## (b) Conflict check: rules first, LLM only when needed

**Decision categories**

| Decision | Meaning | Effect on storage |
|---|---|---|
| ADD | No related fact exists | Insert |
| REINFORCE | Same value is already stored | No new row. Update `last_confirmed_at` and raise `confidence` |
| REFINE | Same fact, but more specific (place, date) | Close the old version and insert a refined version with the same lineage |
| SUPERSEDE | A predicate that can only have one value now has a new value that started later | Close the old version, insert the old fact with `valid_to` set, insert the new fact |
| ADD_HISTORICAL | The new fact's time range ends before the current fact starts | Insert as a closed interval. The current fact is untouched |
| CONTRADICT | Incompatible values with overlapping time ranges that can't be ordered | Insert, mark both as `contested`, lower `confidence` |
| COEXIST | A predicate that can have many values | Insert |

**Pseudocode**

```python
def resolve(new, db):
    cands = db.active_facts(subject=new.subject, predicate=new.predicate)    # slot lookup
    if new.predicate == "other":
        cands += db.vec_neighbors(new.statement, k=5, min_sim=0.85)          # fuzzy fallback
    if not cands:                                       return ADD
    for old in cands:
        if same_value(old, new):                        return REINFORCE(old)
        if more_specific(new, old):                     return REFINE(old)
        if cardinality(new.predicate) == "many":        continue             # COEXIST
        if new.valid_to and new.valid_to <= old.valid_from: return ADD_HISTORICAL
        if later(new.valid_from, old.valid_from):       return SUPERSEDE(old)
        if overlaps_and_unordered(new, old):            return CONTRADICT(old)
    if new.predicate == "other" and cands:
        return llm_adjudicate(new, cands)               # constrained to the enum above
    return COEXIST
```

**Notes**
- `same_value` compares after alias normalisation ("Bengaluru" counts as "Bangalore"). Only fall back to an embedding similarity above 0.92 when that fails.
- `more_specific` checks whether the new object contains the old one ("Koramangala, Bangalore" ⊃ "Bangalore") or the new date is more precise than the old one.
- `later()` compares dates of different precision by their earliest possible day. If the order is still unclear, treat the pair as unordered.
- Every decision goes into `conflict_log` with `method = 'rule' | 'llm'`. Report the **share of decisions that needed the LLM**.

## (c) Hybrid retrieval scoring

```
1. filter      : current facts (default) or valid-time query at `as_of`; episodes always eligible
2. candidates  : C = vec_top50(query) ∪ fts_top50(query)      over facts and episodes
3. fuse        : rrf(d) = Σ_{r∈{vec,fts}} 1 / (60 + rank_r(d))    → min-max normalise to [0,1]
4. recency     : rec(d) = exp(-ln2 · age_days(d) / half_life[predicate])
                 age measured from last_confirmed_at, else valid_from (episodes: occurred_at)
5. importance  : imp(d) = importance / 5      (episodes: 0.5)
6. score       : score = w_rel·rrf + w_rec·rec + w_imp·imp
7. slot history: for each fact with earlier versions in its lineage, attach a short timeline
```

| Weight | Start value | Tune over |
|---|---|---|
| `w_rel` | 0.70 | {0.5, 0.6, 0.7, 0.8} |
| `w_rec` | 0.15 | {0.0, 0.1, 0.15, 0.25} |
| `w_imp` | 0.15 | {0.0, 0.1, 0.15, 0.25} |
| RRF `k` | 60 | leave at 60 |
| candidates per retriever | 50 | {20, 50} |

- Tune on the **dev split only** (see [08-evaluation.md](08-evaluation.md)).
- **Slot history example:** `lives_in: Bangalore (since 2025-05); previously Pune (2024-03 → 2025-05)`. That answers most temporal questions without having to detect what the query is asking for, which is left for v2.
- Return `score_parts` with every result, for debugging and for the demo.

## (d) Decay and forgetting

**MVP**
- **Decay only affects ranking**, through the recency term with a half-life set per predicate:
  - `plans_to`: 30 days
  - `likes`: 180 days
  - `job_title`: 365 days
  - `allergy`: 3650 days
- **Nothing is deleted automatically.**
- `forget(fact_id, hard=false)`:
  - A **soft forget** sets `tx_to = now` and `status = 'forgotten'`. The fact drops out of every default query, and the audit trail stays.
  - A **hard forget** also deletes the `fact_vec` and FTS rows, blanks `statement` and `object_text`, and writes a tombstone to `conflict_log`. This is for privacy requests.
- Every returned fact gets `access_count += 1` and `last_confirmed_at`. Don't count benchmark reads, or they skew the evaluation.

**v2**
- A consolidation job that hides facts with `importance <= 2 AND access_count = 0 AND age > 3·half_life` from default retrieval.
- Evaluate it with decay on and off, because it will probably cost benchmark accuracy.
