---
tags:
- msc_conversion
- matrix_spec
---
- Conversion notes for a state event + account-data event + new v1 endpoint style (MSC4152 room labels): new client-server endpoint file under data/api/client-server/ (servers.variables.basePath.default /_matrix/client/v1, GET path "/rooms/{roomId}/labels", security accessTokenBearer, 429 rate_limited, tags "Room discovery"); event schema state event inlines core-event-schema/state_event.yaml, account data inlines event.yaml; examples under data/event-schemas/examples as JSON with "$ref": "core/state_event.json" or "core/event.json".
- An event link anchor is the event type anchorized: `m.room.labels` -> `/client-server-api/#mroomlabels`.
- publicRooms chunk definition data/api/client-server/definitions/public_rooms_chunk.yaml is shared by client+federation /publicRooms and room summary/space hierarchy, so adding a property there covers all.
- [[unstable]] api+operation_id pointers are JSON Pointers into the resolved operation object (e.g. /parameters/3, /responses/200/content/application~1json/schema/...). Event field pointers are into the resolved event schema (e.g. /properties/content/properties/labels).
- Validation from /work/spec: python3 scripts/check-openapi-sources.py, check-json-schemas.py, check-event-schema-examples.py (all exit 0 expected). They need relative refs resolved from cwd=/work/spec.