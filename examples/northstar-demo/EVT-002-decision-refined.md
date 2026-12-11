---
id: EVT-002-decision-refined
project_id: northstar-demo
type: Event
title: Decision refined after duplicate-sync finding
status: recorded
recorded_by: demo-owner
created_at: "2026-12-05"
sensitivity: public
license_status: CC0-1.0
source_ids: [EVT-001-field-test-failure]
relations:
  - type: refines
    target_id: DEC-001-offline-first
tags: [demo, event, decision-history]
summary: The fictional owner adds an explicit conflict-review rule while preserving the original offline-first intent.
epistemic_status: synthetic-event
---

Fictional change note: preserve both colliding drafts and request coordinator review; do not silently select a winner. The motivating observation is the synthetic event `EVT-001`.

This event records why the decision changed. The decision record remains the current summary; this event preserves the transition and the earlier context.
