# ChuringaMemory Context Package · v1

A Context Package is a bounded project-scoped snapshot for a task. The caller selects an explicit project, provides task text and may supply a character budget. Treat `package_id` as the identifier of the returned package and `memory_revision` as the revision of the project snapshot used to form it. Reusing a project ID alone does not pin the revision.

Use `records` in the emitted order. `record_ids` identifies the included records. `source_ids` and `relations` preserve provenance references. `selection` gives inclusion priorities and reasons; `omission_reasons` records decisions about budget-excluded records. `coverage_by_type` is a count by record type. Selection is deterministic and lexical in the v1 implementation.

Check `truncated`, `omitted_record_ids`, `omitted_links`, `unresolved_links`, `unresolved_identifiers` and `known_gaps` before treating a package as complete. An omitted link refers to an available record excluded from the package. An unresolved link refers to a target unavailable to the selected retrieval scope. Keep the `epistemic_notice` and `output_constraints` with the package. Preserve the distinctions between source claims, decisions, interpretations, hypotheses and unknowns.

The character budget applies to selected record text and does not cap the byte length of the complete JSON response. Lists can be `null`; clients may display those as empty while preserving the original wire value when exporting the package.

[Package schema](schemas/context-package.schema.json)
