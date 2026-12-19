---
tags:
- matrix_spec
- msc_conversion
- conventions
---
Account-data event schema: data/event-schemas/schema/m.<name>.yaml uses `allOf: [{$ref: core-event-schema/event.yaml}, {title, type: object, properties: {content: {type: object, properties: ...}}}]` (no `type` enum on the event; compare m.invite_permission_config.yaml). Example in data/event-schemas/examples/m.<name>.yaml is JSON-format with `"$ref": "core/event.json"`, `"type": "<event type>"`, `"content": {...}`.
