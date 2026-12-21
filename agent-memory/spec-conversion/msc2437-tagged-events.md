---
tags:
- msc2437
- msc_conversion
- matrix_spec
---
MSC2437 (store tagged events in room account data) conversion:
- Reuses existing room account data endpoints (getAccountDataPerRoom/setAccountDataPerRoom); no [[alias]], no [[unstable]] (MSC gives no unstable prefix), no blocks.
- One new account-data event: data/event-schemas/schema/m.tagged_events.yaml (allOf core-event-schema/event.yaml, content.tags map; tag names -> object keyed by event ID via patternProperties "^\\$" + x-pattern-format mx-event-id, info fields keywords/origin_server_ts/tagged_at optional) + example data/event-schemas/examples/m.tagged_events.yaml.
- 255-byte tag-name limit approximated with propertyNames.maxLength: 255 (chars not bytes) and stated in description; namespace/special-tag/client rules all go in the new event's schema description (no blocks).
- Validators from /work/spec: check-event-schema-examples.py, check-json-schemas.py, check-openapi-sources.py all exit 0.
