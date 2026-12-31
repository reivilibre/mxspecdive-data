---
tags:
- msc2765
- msc_conversion
- matrix_spec
---
MSC2765 (widget avatars) → requires-only conversion: `requires = [2762]`.
- Adds optional `avatar_url` (MXC URI, unstable `org.matrix.msc2765.avatar_url`) to the widget definition in `m.widget` / `m.widgets` event content, plus client guidance (optional avatar rendering, use the media thumbnail API).
- Neither event exists in /work/spec; the widget definition is MSC2762's. Same family as MSC2813/2872/3869/4407 — check whether `data/api/client-server/widget.yaml` or `schema/m.widget.yaml` exists before assuming MSC2762 is absent.