# 3. Data model

## Schema

```sql
CREATE TABLE predicates (
  name            TEXT PRIMARY KEY,          -- 'lives_in', 'works_at', 'likes'
  cardinality     TEXT NOT NULL CHECK (cardinality IN ('one','many')),
  half_life_days  REAL NOT NULL DEFAULT 365, -- used by the recency score
  description     TEXT                       -- shown to the extraction LLM
);

CREATE TABLE entities (
  id INTEGER PRIMARY KEY,
  canonical_name TEXT NOT NULL,
  type TEXT,                                 -- person|place|org|thing|user
  created_at TEXT NOT NULL
);
CREATE TABLE entity_aliases (
  alias TEXT PRIMARY KEY COLLATE NOCASE,     -- 'Bengaluru' -> Bangalore
  entity_id INTEGER NOT NULL REFERENCES entities(id)
);

CREATE TABLE episodes (
  id INTEGER PRIMARY KEY,
  session_id TEXT,
  role TEXT,                                 -- user|assistant
  content TEXT NOT NULL,
  occurred_at TEXT NOT NULL,                 -- session timestamp
  content_hash TEXT NOT NULL
);

CREATE TABLE facts (
  id               INTEGER PRIMARY KEY,
  lineage_id       INTEGER NOT NULL,         -- same logical fact across versions
  subject_id       INTEGER NOT NULL REFERENCES entities(id),
  predicate        TEXT NOT NULL REFERENCES predicates(name),
  object_text      TEXT NOT NULL,
  object_entity_id INTEGER REFERENCES entities(id),
  statement        TEXT NOT NULL,            -- "User lives in Bangalore"
  -- valid time: when it was true in the world
  valid_from       TEXT,
  valid_to         TEXT,                     -- NULL = still true
  time_precision   TEXT CHECK (time_precision IN ('day','month','year','unknown')),
  -- transaction time: when the system believed it
  tx_from          TEXT NOT NULL,
  tx_to            TEXT,                     -- NULL = current belief
  superseded_by    INTEGER REFERENCES facts(id),
  status           TEXT NOT NULL DEFAULT 'active', -- active|contested|forgotten
  confidence       REAL NOT NULL DEFAULT 0.8,
  importance       INTEGER NOT NULL DEFAULT 3,     -- 1..5
  last_confirmed_at TEXT,
  access_count     INTEGER NOT NULL DEFAULT 0,
  episode_id       INTEGER REFERENCES episodes(id)
);
CREATE INDEX ix_facts_slot    ON facts(subject_id, predicate, tx_to);
CREATE INDEX ix_facts_lineage ON facts(lineage_id);

-- vectors (sqlite-vec); 384 dims assumes a small sentence-transformers model
CREATE VIRTUAL TABLE fact_vec USING vec0(fact_id INTEGER PRIMARY KEY, embedding float[384]);
CREATE VIRTUAL TABLE ep_vec   USING vec0(episode_id INTEGER PRIMARY KEY, embedding float[384]);

-- keyword search (FTS5, external content)
CREATE VIRTUAL TABLE facts_fts USING fts5(statement, object_text,
  content='facts', content_rowid='id', tokenize='porter');
CREATE VIRTUAL TABLE ep_fts USING fts5(content,
  content='episodes', content_rowid='id', tokenize='porter');

CREATE TRIGGER facts_ai AFTER INSERT ON facts BEGIN
  INSERT INTO facts_fts(rowid, statement, object_text)
  VALUES (new.id, new.statement, new.object_text);
END;
CREATE TRIGGER facts_ad AFTER DELETE ON facts BEGIN
  INSERT INTO facts_fts(facts_fts, rowid, statement, object_text)
  VALUES ('delete', old.id, old.statement, old.object_text);
END;
CREATE TRIGGER facts_au AFTER UPDATE OF statement, object_text ON facts BEGIN
  INSERT INTO facts_fts(facts_fts, rowid, statement, object_text)
  VALUES ('delete', old.id, old.statement, old.object_text);
  INSERT INTO facts_fts(rowid, statement, object_text)
  VALUES (new.id, new.statement, new.object_text);
END;
-- (same three triggers for episodes -> ep_fts)

CREATE TABLE conflict_log (
  id INTEGER PRIMARY KEY,
  new_fact_id INTEGER,
  old_fact_id INTEGER,
  decision TEXT NOT NULL,   -- ADD|REINFORCE|REFINE|SUPERSEDE|ADD_HISTORICAL|CONTRADICT|COEXIST
  method TEXT NOT NULL,     -- 'rule' | 'llm'
  rationale TEXT,
  created_at TEXT NOT NULL
);

CREATE TABLE extract_cache (
  content_hash TEXT NOT NULL,
  model TEXT NOT NULL,
  prompt_version TEXT NOT NULL,
  output_json TEXT NOT NULL,
  PRIMARY KEY (content_hash, model, prompt_version)
);
```

## Rules for the two time ranges

1. Rows are **never updated in place**, with one exception: closing `tx_to`, plus setting `superseded_by` and `status` at the same moment.
2. A correction closes the old row (`tx_to = now`) and inserts a **new version** with the corrected valid time and the same `lineage_id`.
3. A **current fact** is `valid_to IS NULL AND tx_to IS NULL AND status != 'forgotten'`.
4. A **valid-time query at date T** is `valid_from <= T AND (valid_to IS NULL OR T < valid_to) AND tx_to IS NULL`.
5. A **transaction-time query at date K** ("what did we believe on K?") is `tx_from <= K AND (tx_to IS NULL OR K < tx_to)`.

## Walkthrough: Pune → Bangalore

### Session A, 2024-03-10: "I just moved into my flat in Pune."

Extraction produces `(user, lives_in, Pune, valid_from=2024-03, precision=month)`. There's no existing fact for `(user, lives_in)`, so the decision is **ADD**.

| id | lineage | obj | valid_from | valid_to | tx_from | tx_to | superseded_by |
|---|---|---|---|---|---|---|---|
| 1 | 1 | Pune | 2024-03 | NULL | 2024-03-10 | NULL | NULL |

### Session B, 2025-06-02: "Moved to Bangalore last month, loving the weather."

"Last month" resolves to 2025-05. `lives_in` can only have one value, the new value is different, and its start date is later than row 1's. Decision: **SUPERSEDE**.

| id | lineage | obj | valid_from | valid_to | tx_from | tx_to | superseded_by |
|---|---|---|---|---|---|---|---|
| 1 | 1 | Pune | 2024-03 | NULL | 2024-03-10 | **2025-06-02** | 3 |
| 2 | 1 | Pune | 2024-03 | **2025-05** | 2025-06-02 | NULL | 3 |
| 3 | 3 | Bangalore | 2025-05 | NULL | 2025-06-02 | NULL | NULL |

Row 1 is closed in transaction time. Row 2 is the corrected version, which now knows when Pune ended. Row 3 is the new current fact.

| Query | Filter | Result |
|---|---|---|
| Where does the user live now? | current | Bangalore (row 3) |
| Where did the user live in Dec 2024? | valid-time query at 2024-12 | Pune (row 2) |
| What did we believe on 2025-01-01? | transaction-time query at 2025-01-01 | Pune, still open-ended (row 1) |

### Session C, 2025-08-15: "I lived in Mumbai before Pune."

This fact's time range ends **before** the current fact starts. Decision: **ADD_HISTORICAL**, inserted as a closed interval.

| id | lineage | obj | valid_from | valid_to | tx_from | tx_to | superseded_by |
|---|---|---|---|---|---|---|---|
| 4 | 4 | Mumbai | unknown | 2024-03 | 2025-08-15 | NULL | NULL |

Without the ADD_HISTORICAL rule, a naive system would let Mumbai replace Bangalore, which is a classic bug. Make this scenario a unit test.

### Session D, 2025-09-01: "Actually I left Pune in April, not May."

Same value, more precise time. Decision: **REFINE**. Close row 2 (`tx_to = 2025-09-01`) and insert row 5 (Pune, 2024-03 → 2025-04, lineage 1). Row 3's `valid_from` gets corrected the same way (close it, insert row 6). The full lineage is now visible through `get_fact_history`.
