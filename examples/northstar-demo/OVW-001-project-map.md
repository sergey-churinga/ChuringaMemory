---
id: OVW-001-project-map
project_id: northstar-demo
type: ProjectOverview
title: Northstar Workshop project map
status: active
recorded_by: demo-curator
created_at: "2026-12-05"
sensitivity: public
license_status: CC0-1.0
source_ids: []
relations:
  - type: core
    target_id: SRC-001-launch-brief
  - type: core
    target_id: DEC-001-offline-first
  - type: core
    target_id: EVT-001-field-test-failure
  - type: core
    target_id: TASK-001-retest-offline-queue
tags: [demo, navigation, synthetic]
summary: Navigation map for a fictional community workshop scheduling project.
epistemic_status: synthesized-navigation
---

Northstar Workshop is a fictional scheduling tool for a fictional repair collective. The team's goal is to coordinate reservations while preserving a paper-based fallback. This is a synthetic example, not a real customer or deployment.

Current state: an offline-first decision is active; a field test exposed that a delayed sync can duplicate reservations; a follow-up task is open. The project has not established a reliable offline conflict-resolution rule. See `UNK-001-sync-conflict-policy.md`.

Agents: `agent-planner` may prepare task suggestions; `agent-archivist` may retrieve approved public/project records. Neither may alter accepted decisions without owner review.
