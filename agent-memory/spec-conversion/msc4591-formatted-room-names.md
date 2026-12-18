---
tags:
- matrix_spec
- msc_conversion
- msc4591
---
matrix-spec conversion for MSC4591 (formatted room names):
- `m.formatted_name` added to `data/event-schemas/schema/m.room.name.yaml` + example; shared `data/api/client-server/definitions/formatted_room_name.yaml` reused by `public_rooms_chunk.yaml` (room summary & hierarchy via `room_summary.yaml`).
- New prose is a `##### Formatted room names` subsection in `content/client-server-api/modules/instant_messaging.md` (next to the room event shortcodes), plus paragraphs in `modules/spaces.md` and `_index.md` (room directory / room summaries).
- MSC4591 has no endpoints: conversion.toml is notes only (no `requires` — MSC4589 rules are restated in full).
- Spec is at v1.20 / changelog latest; new content uses `{{% added-in v="1.21" %}}`.
- Validation: from `/work/spec`, run `python3 scripts/check-json-schemas.py`, `check-event-schema-examples.py`, `check-openapi-sources.py` (all exit 0; output large, redirect/filter).