# ChuringaMemory Workspace HTTP read interface · v1

The following GET routes are scoped to the loopback server and same browser origin as Workspace. The client selects the project explicitly. Project results use the JSON envelope `{api_version, project_id, memory_revision, value}`, with `api_version` set to `1`. The project list returns an array. Read responses are not cacheable.

| Path under `/api/workspace/v1/` | Query parameters | Value |
| --- | --- | --- |
| `projects` | None | Array of objects with `id`, `title` and `status`, without storage paths. |
| `records` | `project_id`, optional `q` and `expected_revision` | Accessible record headers with `id`, `project_id`, `type`, `title` and `status`. Without a query, the permitted index. Search can return up to 100 headers. |
| `record` | `project_id`, `record_id`, optional `expected_revision` | One accessible record identified by exact ID. |
| `context` | `project_id`, `task`, `max_chars`, optional `expected_revision` | Context Package for the requested task. Accepted budget is 100–200,000 characters. |
| `home` | `project_id`, optional `limit` from 1 to 100, default 20 | Engine and memory availability, agent activity state, and bounded observations with coverage and known losses. |

When using `expected_revision`, treat `409 revision_changed` as a signal to refresh the project index before repeating the requested read. The original project's late response must not update a newly selected project's view. `400 invalid_request` covers invalid parameters. `404 unavailable` covers inaccessible project or record resources. The host, origin and method guard can also reject a request before it reaches the route. For the search and task text, the limit is 2,048 UTF-8 bytes.

Home is part of the intended release surface. Clients must handle an unavailable Home route on a build that does not expose it. When Home is available, it can report an unavailable or disabled journal. Absence of events cannot establish absence of activity. Agent attribution and memory revision must remain unknown when the Engine lacks confirmed information. This document covers the read-only interface.
