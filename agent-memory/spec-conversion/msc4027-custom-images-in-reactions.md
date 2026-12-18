---
tags:
- msc4027
- msc_conversion
- matrix_spec
---
matrix-spec conversion for MSC4027 (custom images in reactions):
- `m.reaction` has own schema data/event-schemas/schema/m.reaction.yaml (not core-event-schema/event.yaml content); added optional `shortcode` there with `maxLength: 100` (JSON Schema has no byte-length keyword; mention bytes in description).
- `m.recent_emoji` items are `data/api/client-server/definitions/recent_emoji.yaml` (`emoji` description widened).
- Extra event example with a `$` variant goes in data/event-schemas/examples/m.reaction$custom_image.yaml (auto-rendered/validated; `git add -N` it).
- mention as event-sub-variant: yes.
