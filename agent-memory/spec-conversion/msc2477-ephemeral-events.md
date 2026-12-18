---
tags:
- matrix_spec
- msc_conversion
---
matrix-spec conversion for MSC2477 (user-defined ephemeral events):
- New CS endpoint file data/api/client-server/ephemeral_events.yaml (PUT /rooms/{roomId}/ephemeral/{eventType}/{txnId}, operationId sendEphemeralEvent, basePath /_matrix/client/v1).
- Ephemeral events are core-event-schema/event.yaml (not a dedicated schema); sync's rooms.join.<id>.ephemeral uses definitions/ephemeral_event_batch.yaml with anyOf of core event and definitions/ephemeral_room_event.yaml (sender+origin_server_ts, optional in practice for m.* events).
- SS EDU additions go in data/api/server-server/definitions/edu.yaml (fields optional; m.* EDUs may omit).
- In sync.yaml the joined-rooms map is patternProperties "^!" (not additionalProperties) — JSON pointers for blocks must use `patternProperties/^!/`.
- New API files with non-v3 basePath: set servers.variables.basePath.default accordingly (v1 here). Validation scripts check-openapi-sources.py / check-json-schemas.py / check-event-schema-examples.py all pass from /work/spec.
