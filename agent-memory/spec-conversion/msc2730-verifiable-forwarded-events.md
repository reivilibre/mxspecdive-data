---
tags:
- msc2730
- msc_conversion
- matrix_spec
---
MSC2730 (verifiable forwarded events) conversion:
- New CS endpoint in own file data/api/client-server/forward_events.yaml (PUT /rooms/{roomId}/event/{eventId}/forward/{targetRoomId}/{txnId}, operationId forwardEvent, basePath /_matrix/client/v1); no content/ shortcode includes it, so it is not rendered by the site pages (noted in conversion.toml).
- `m.forwarded` is not a new event type: it is a field in `m.room.message` content (`/properties/content/properties/m.forwarded`) and the validation result in `unsigned` (`/properties/unsigned/allOf/1/properties/m.forwarded` because unsigned is allOf[unsigned_prop, added], and also added to definitions/client_event_without_room_id.yaml unsigned and server-server components/pdu_base.yaml unsigned).
- MSC's unstable prefix is net.maunium.msc2730, not org.matrix.msc2730; the unstable name is net.maunium.msc2730.forwarded.
- A `$`-variant example (m.room.message$m.forwarded.yaml) is auto-validated against m.room.message.yaml; `git add -N` new files so the diff shows them.
- Validators from /work/spec: check-json-schemas.py, check-openapi-sources.py, check-event-schema-examples.py all exit 0.
