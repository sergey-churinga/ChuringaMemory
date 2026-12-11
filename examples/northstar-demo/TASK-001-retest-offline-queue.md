---
id: TASK-001-retest-offline-queue
project_id: northstar-demo
type: TaskState
title: Specify and retest offline conflict review
status: open
recorded_by: agent-planner
created_at: "2026-12-05"
sensitivity: public
license_status: CC0-1.0
source_ids: [EVT-001-field-test-failure]
relations:
  - type: caused_by
    target_id: EVT-001-field-test-failure
  - type: informed_by
    target_id: DEC-001-offline-first
tags: [demo, task, open]
summary: Define a coordinator review flow for duplicate offline drafts and test that historical attribution survives synchronization.
epistemic_status: synthetic-plan
---

Owner: coordinator (unassigned in this synthetic story). Acceptance criteria:

1. Both colliding drafts remain visible with their fictional author and creation time.
2. No agent silently deletes or confirms either draft.
3. A coordinator choice is recorded as a new event linked to the drafts and decision.
4. A new agent can explain why the task exists using the source, event and decision links.

The task is not completed; no test results are claimed.
