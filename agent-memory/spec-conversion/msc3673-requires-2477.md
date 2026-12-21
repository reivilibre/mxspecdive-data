---
tags:
- msc_conversion
- matrix_spec
---
MSC3673 (encrypted ephemeral data units) -> requires-only conversion: `requires = [2477]`, no spec edits.
- MSC3673 targets the generic ephemeral send endpoint `rooms/{roomId}/ephemeral/{eventType}/{txnId}` that MSC2477 adds, and `/sync` ephemeral reception of custom ephemeral events. Neither is in the checkout (only typing/receipt ephemeral events exist). An earlier MSC2477 conversion note describes adding `ephemeral_events.yaml` (operationId sendEphemeralEvent) — that file is NOT in the tree, confirming the dependency.
- MSC3673 adds no new event types or fields: it reuses the existing `m.room.encrypted` content envelope and Olm/Megolm key sharing.
