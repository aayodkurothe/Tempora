# 5. MCP API

Built with `FastMCP` from the official `mcp` Python package, over the stdio transport. Type hints on each tool function become the input schema, and Pydantic return models give clients structured output. **Check** the current SDK version and how it supports structured output, because this has changed between spec revisions.

## Tool summary

| Tool | Purpose | Side effects |
|---|---|---|
| `add_memory` | Ingest text, extract facts, resolve conflicts | Writes episodes, facts and `conflict_log`. Calls the LLM. Takes seconds |
| `search_memory` | Hybrid retrieval, current or at a point in time | Read-only, apart from updating access stats |
| `get_fact_history` | Full timeline of a slot or a lineage | Read-only |
| `forget` | Soft or hard removal of a fact | Writes |

## `add_memory`

**Input**
```json
{
  "type": "object",
  "properties": {
    "text":        {"type": "string", "description": "Raw message or session transcript"},
    "occurred_at": {"type": "string", "format": "date-time", "description": "Defaults to now"},
    "session_id":  {"type": "string"},
    "role":        {"type": "string", "enum": ["user", "assistant"], "default": "user"}
  },
  "required": ["text"]
}
```

**Output**
```json
{
  "episode_id": 42,
  "facts": [
    {"id": 3, "statement": "User lives in Bangalore", "decision": "SUPERSEDE",
     "affected_fact_ids": [1, 2]}
  ]
}
```

## `search_memory`

**Input**
```json
{
  "type": "object",
  "properties": {
    "query":            {"type": "string"},
    "k":                {"type": "integer", "default": 10, "minimum": 1, "maximum": 50},
    "as_of":            {"type": "string", "format": "date", "description": "Valid-time query at this date; omit for current"},
    "include_history":  {"type": "boolean", "default": true},
    "include_episodes": {"type": "boolean", "default": true}
  },
  "required": ["query"]
}
```

**Output**
```json
{
  "results": [
    {"type": "fact", "id": 3, "text": "User lives in Bangalore",
     "valid_from": "2025-05", "valid_to": null, "score": 0.82,
     "score_parts": {"rel": 0.91, "rec": 0.74, "imp": 0.8},
     "history": [{"object": "Pune", "valid_from": "2024-03", "valid_to": "2025-05"}]},
    {"type": "episode", "id": 17, "text": "Moved to Bangalore last month...",
     "occurred_at": "2025-06-02", "score": 0.64,
     "score_parts": {"rel": 0.78, "rec": 0.70, "imp": 0.5}}
  ]
}
```

## `get_fact_history`

**Input** (either `fact_id`, or `subject` together with `predicate`)
```json
{
  "type": "object",
  "properties": {
    "fact_id":   {"type": "integer"},
    "subject":   {"type": "string"},
    "predicate": {"type": "string"},
    "include_tx_history": {"type": "boolean", "default": false,
      "description": "Also return rows the system later corrected"}
  }
}
```

**Output**
```json
{
  "timeline": [
    {"id": 2, "object": "Pune", "valid_from": "2024-03", "valid_to": "2025-05",
     "tx_from": "2025-06-02", "tx_to": null, "decision": "SUPERSEDE"},
    {"id": 3, "object": "Bangalore", "valid_from": "2025-05", "valid_to": null,
     "tx_from": "2025-06-02", "tx_to": null, "decision": "ADD"}
  ]
}
```

## `forget`

**Input**
```json
{
  "type": "object",
  "properties": {
    "fact_id": {"type": "integer"},
    "hard":    {"type": "boolean", "default": false},
    "reason":  {"type": "string"}
  },
  "required": ["fact_id"]
}
```

**Output**
```json
{"forgotten_ids": [3], "hard": false}
```

## Design notes

- **Write tool descriptions for the agent.** For example, `search_memory` should say "Call before answering any question about the user's past or preferences." Tool descriptions decide whether agents use the memory at all.
- **Errors:** return MCP tool errors with readable messages, for example `"fact 99 not found"`. Never return raw stack traces.
- **Namespaces:** in the MVP, the server is started with `--db path/to/user.db`. Multi-user support is v2.
- **v2 tools:** `list_entities`, `merge_entities`, `forget` by query, and an MCP resource `memory://profile` holding the current facts as a compact profile.
