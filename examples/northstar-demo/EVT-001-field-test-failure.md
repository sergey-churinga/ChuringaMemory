---
id: EVT-001-field-test-failure
project_id: northstar-demo
type: Event
title: Fictional field test produced a duplicate reservation
status: recorded
recorded_by: demo-observer
created_at: "2026-12-05"
sensitivity: public
license_status: CC0-1.0
source_ids: []
relations:
  - type: tested_decision
    target_id: DEC-001-offline-first
  - type: caused_followup
    target_id: TASK-001-retest-offline-queue
tags: [demo, event, synthetic, history]
summary: Two offline devices accepted the same time slot and sync displayed a duplicate; no real test occurred.
epistemic_status: synthetic-event
---

This event is fictional and was authored as a demonstration record; it describes no actual test. In the example story, two coordinators independently drafted a reservation for the same time slot while disconnected. After synchronization, the calendar showed both entries.

Consequence: the team did not discard the offline-first decision, but opened `TASK-001-retest-offline-queue` and recorded the uncertainty in `UNK-001-sync-conflict-policy.md`.
