# ChuringaMemory Context Package · v1

A Context Package is a bounded project-scoped snapshot for a task. The caller selects an explicit project, provides task text and may supply a character budget. Treat `package_id` as the identifier of the returned package and `memory_revision` as the revision of the project snapshot used to form it. Reusing a project ID alone does not pin the revision.

Use `records` in the emitted order. `record_ids` identifies the included records. `source_ids` and `relations` preserve provenance references. `selection` gives inclusion priorities and reasons; `omission_reasons` records decisions about budget-excluded records. `coverage_by_type` is a count by record type. Selection is deterministic and lexical in the v1 implementation.

Inspect `truncated`, `omitted_record_ids`, `omitted_links`, `unresolved_links`, `unresolved_identifiers` and `known_gaps` when reading a package. An omitted link refers to an available record excluded from the package. An unresolved link refers to a target unavailable to the selected retrieval scope. Keep the `epistemic_notice` and `output_constraints` with the package. Preserve the distinctions between source claims, decisions, interpretations, hypotheses and unknowns.

The character budget applies to selected record text and does not cap the byte length of the complete JSON response. Lists can be `null`; clients may display those as empty while preserving the original wire value when exporting the package.

### Continuity diagnostics in Engine 0.1.0-rc.4

A new session can request continuity with a generic task and a budget of 8000 characters. The Engine reserves budget for the current task and its governing records, then considers supplementary records. It can continue after a record does not fit. An active `TaskState` with the `current-task` tag can identify the current task without record IDs in the request.

| Field | Wire type | Meaning |
| --- | --- | --- |
| `completeness` | `complete`, `incomplete` or `unknown` | `complete` means the active task and all applicable mandatory information identified by the Engine are included. `incomplete` means mandatory information was omitted or a mandatory target was unavailable. `unknown` means the Engine could not establish `completeness`, for example when there is no active `TaskState`. |
| `omitted_required_record_ids` | Array of strings | Mandatory records excluded because of the character budget. |
| `unavailable_required_record_ids` | Array of strings | Targets of mandatory links unavailable in the selected project scope. The response does not distinguish missing and inaccessible targets. |
| `required` | Optional boolean on `selection` and `omission_reasons` entries | true marks a mandatory record. The Engine may omit the flag when it is false. |

Use `completeness` independently of `truncated`. A `complete` package can omit optional records, and an `unknown` package may fit entirely within budget. A legacy package without `completeness` has `unknown` continuity `completeness`. The two new lists are arrays when present. An empty array reports no gaps in that category, while an absent field carries no diagnostic assertion.

These fields belong to the Context Package itself: the CLI response body, MCP `context_package`, or Workspace HTTP value. This revision adds optional properties to the strict schema so existing packages still validate. Existing strict consumers can update their validator or use a boundary adapter. After validating an extended package, an adapter may remove exactly the three optional top-level diagnostics and `required` from entries in both `selection` and `omission_reasons`, then validate the projection against the previous schema. Preserve the original response for export and use `unknown` for continuity `completeness` in the legacy view. If a supported consumer cannot be updated or adapted, decide versioning or negotiation before sending it the extended payload.

[Package schema](schemas/context-package.schema.json)
