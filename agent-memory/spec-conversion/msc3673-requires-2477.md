---
tags:
- msc_conversion
- matrix_spec
---
MSC3673 (encrypted ephemeral data units) — now convertible: MSC2477 IS in /work/spec (data/api/client-server/ephemeral_events.yaml, PUT /rooms/{roomId}/ephemeral/{eventType}/{txnId}, operationId sendEphemeralEvent, basePath /_matrix/client/v1; sync ephemeral batch in definitions/ephemeral_event_batch.yaml).
- No new endpoints/events/fields/unstable names: reuses m.room.encrypted event type + content envelope (m.room.encrypted.yaml) and general Olm/Megolm key sharing.
- Added definitions/encrypted_ephemeral_event.yaml (a branch in ephemeral_event_batch.yaml anyOf) + example m.room.encrypted$ephemeral.yaml (also listed in sync.yaml join example); encrypted-send note in sendEphemeralEvent description.
- Blocks: E2EE Megolm prose (quote on "When a client receives a Megolm session...") + sync join ephemeral property pointer (/responses/200/content/application~1json/schema/properties/rooms/properties/join/patternProperties/^!/properties/ephemeral).
- Note: this file previously said requires=[2477] because ephemeral_events.yaml was absent from an old checkout; things change between pipeline runs.