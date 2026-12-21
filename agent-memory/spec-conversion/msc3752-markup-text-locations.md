---
tags:
- msc3752
- msc_conversion
- matrix_spec
---
MSC3752 (markup locations for text):
- Adds three keyed value types for the `m.markup.location` object of MSC3574 (not in spec): `m.markup.text.position`, `m.markup.text.quote`, `m.markup.text.range`.
- Placed as standalone named definitions data/api/client-server/definitions/m.markup.text.{position,quote,range}.yaml (like m.relates_to / m.mentions: title = identifier, `example` object), not `event-schemas/schema/components/` (those are anonymous subschemas).
- No events/endpoints/aliases/event_kind/unstable/block entries: the types are not reachable from any existing event or endpoint in the checkout (MSC3574 absent) — noted in conversion.toml.
- New (untracked) files need `git add -N` so `git diff` shows them for the pipeline.