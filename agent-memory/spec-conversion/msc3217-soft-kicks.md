---
tags:
- msc_conversion
- matrix_spec
- msc3217
---
MSC3217 (soft kicks) — single new optional boolean content property on the existing `m.room.member` event schema (`data/event-schemas/schema/m.room.member.yaml`, quoted key `"m.softkick"`; unstable `org.matrix.msc3217.softkick` via `[[unstable]]` pointer `/properties/content/properties/m.softkick`). Extra example as `data/event-schemas/examples/m.room.member$<suffix>.yaml` (validated by check-event-schema-examples.py automatically; no `$` in schema path lookup). Client behaviour prose (warn/preserve room/offer rejoin/autojoin on invite) in property description + [[block]] anchored on the "A user may wish to force another user to leave a room" paragraph in `content/client-server-api/_index.md`. No new endpoints/events; TOML has no [[alias]]/[[event_kind]].
