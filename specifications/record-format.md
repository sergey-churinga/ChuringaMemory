# ChuringaMemory record format · v1

A record is a UTF-8 Markdown document with a YAML mapping between opening and closing lines containing `---`. Markdown content follows the closing delimiter. The JSON Schema describes the JSON-compatible header, and its `wire-record` definition describes records emitted by the retrieval APIs.

The header requires non-empty `id`, `project_id`, `type`, `title`, `status`, `recorded_by` and `created_at`. A record intended for retrieval also declares its `sensitivity` as `public` or `project`. The project ID must match the explicitly selected project. Use stable record IDs within a project. `source_ids` lists source record IDs. `relations` is an ordered list of objects with `type` and `target_id`. Optional descriptive fields are `license_status`, `tags`, `summary` and `epistemic_status`. Unknown header keys are rejected.

The retrieval form adds `body`, `hash` and `source_hash`. These fields belong to the server response. Filesystem locations and raw file bytes are outside this representation. Record hashes and the memory revision are distinct. Treat hashes as opaque version or provenance identifiers at the client boundary.

Structural validation does not authorize disclosure, detect duplicate IDs across a project or resolve relations. The Engine applies its project and sensitivity rules. DevelopmentalState and DevelopmentalReflection are outside the public retrieval surface. A public file license and a project's runtime access policy are separate controls.

[Structural schema](schemas/record.schema.json)
