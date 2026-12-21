---
tags:
- matrix_spec
- msc_conversion
---
MSC3935 (m.cute_event msgtype) conversion:
- New m.room.message msgtype goes in data/event-schemas/schema/m.room.message$m.cute_event.yaml (allOf core-event-schema/room_event.yaml), auto-picked-up by layouts/_shortcodes/msgtypes.html; example data/event-schemas/examples/m.room.message$m.cute_event.yaml ($ref core/room_event.json).
- Do NOT add an enum to the base m.room.message.yaml content.msgtype: it must stay unconstrained (type string) or other msgtype examples fail check-event-schema-examples.py ('m.video' is not one of ...).
- Unstable msgtype prefix from MSC's "Unstable prefix" section: im.fluffychat.cute_event (not org.matrix.msc3935).
- Validators: check-event-schema-examples.py, check-json-schemas.py, check-openapi-sources.py from /work/spec, all exit 0.
