---
tags:
- msc_conversion
- matrix_spec
---
MSC2872 (move widget `title` to the top level of the widget definition) → requires-only conversion: `requires = [2762]`.

- The widget definition it edits (the `m.widget` state event with `name`/`title`/`data`) exists only in MSC2762's draft widget spec, which is not in /work/spec at all: no widget schema/module/API, no `widget` strings in `data/` or content/ (only the changelog's website-search "widget" and the proposals page mentioning widgets as a concept).
- Both the top-level `title` field and the deprecated `data.title` it replaces are part of that widget definition, so there is nothing in the spec to edit; the unstable name `org.matrix.msc2872.title` applies to the same widget definition's top-level field, so no `[[unstable]]` entry.
- Same disposition family as MSC2813/MSC3869/MSC4407 (widget-API MSCs need MSC2762 first).
