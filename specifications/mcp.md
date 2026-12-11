# ChuringaMemory MCP tools · v1

ChuringaMemory exposes a local read-only MCP server over stdio. Every request supplies the owner-selected `project_id`. Always pass the project explicitly, even when a record ID appears unique.

| Tool | Input | Structured output |
| --- | --- | --- |
| `cm_context_build` | `project_id`, `task`, optional `max_chars` (default 24,000) | `context_package` |
| `cm_memory_search` | `project_id`, literal `query`, optional `limit` (at most 100) | `project_id`, `memory_revision`, `records` |
| `cm_record_read` | `project_id`, exact `record_id` | `project_id`, `record` |

On a fresh chat, build a task-specific Context Package. Inspect its revision and omissions, then read exact records for the claims the task depends on. Preserve project scope and report lookup errors or missing data. A missing or unavailable record must not be inferred from its identifier.

The exposed tools do not modify accepted memory. Use the separately authorized local P2 workflow to propose or accept changes. Exact record reads do not provide a project memory revision in their response. Record hashes are not a substitute for that revision.

Synthetic request arguments for `cm_context_build`:

```json
{"project_id":"northstar-demo","task":"Resume the open offline-queue task","max_chars":8000}
```

The example uses a fictional project ID and requires a local synthetic store configured for that ID.
