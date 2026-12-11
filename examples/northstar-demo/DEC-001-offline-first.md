---
id: DEC-001-offline-first
project_id: northstar-demo
type: Decision
title: Keep reservation entry available offline
status: active
recorded_by: demo-owner
created_at: "2026-12-05"
sensitivity: public
license_status: CC0-1.0
source_ids: [SRC-001-launch-brief]
relations:
  - type: motivated_by
    target_id: SRC-001-launch-brief
  - type: tested_by
    target_id: EVT-001-field-test-failure
  - type: followed_by
    target_id: EVT-002-decision-refined
tags: [demo, decision, offline-first]
summary: Coordinators may draft a reservation offline; synchronization must preserve attribution and surface conflicts for human resolution.
epistemic_status: synthetic-owner-decision
---

Decision: allow coordinators to create a local reservation draft without a network connection. Do not silently merge conflicting confirmed reservations. When a sync conflict is detected, preserve both candidate changes and ask a coordinator to resolve them.

Reason: the fictional brief says some workshop locations have unreliable internet and asks for confirmation attribution. The merge rule is a design choice for this demo; it is not a fact from the source brief.

History: this decision was refined after the field-test event `EVT-001`; see `EVT-002-decision-refined.md`. The earlier version is retained in the event record rather than overwritten.
