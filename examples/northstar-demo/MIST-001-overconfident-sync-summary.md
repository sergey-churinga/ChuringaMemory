---
id: MIST-001-overconfident-sync-summary
project_id: northstar-demo
type: Mistake
title: Agent summary overstated the sync test
status: LeftAsIs
recorded_by: agent-planner
created_at: "2026-12-05"
sensitivity: public
license_status: CC0-1.0
source_ids: [EVT-001-field-test-failure]
relations:
  - type: corrected_by
    target_id: EVT-002-decision-refined
tags: [demo, mistake, calibration]
summary: A synthetic agent draft called a fictional test a confirmed production failure; it was corrected but retained for audit.
epistemic_status: synthetic-mistake
---

In the fictional story, an agent wrote: “The synchronization service causes duplicate reservations in production.” That exceeded the evidence: the only available record was a fictional field-test event, and no production deployment exists in this demo.

Correction: describe it as a synthetic field-test observation and preserve the absence of production evidence. The original mistaken wording is retained here to demonstrate auditable correction rather than silent deletion.
