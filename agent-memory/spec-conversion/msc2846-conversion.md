---
tags:
- msc2846
- msc_conversion
- matrix_spec
---
MSC2846 (decentralising media through CIDs):
- No new endpoint/event/property; only optional query params `room`, `event`, `via` added to media download/thumbnail endpoints: CS authed/content-repo (v3 and v1 variants, 4+3 ops) and SS content_repository (both ops). Shared params appended at end of components.parameters; hint block pointer = index of first new param on each op (authed getContent 2, OverrideName 4, Thumbnail 7; v3 5/6/8; SS 2/6).
- mediaId parameter left as plain string (MSC gives no format/pattern/error); no [[alias]]/[[event_kind]]/[[unstable]].
- Block quotes: content/client-server-api/modules/content_repo.md paragraphs (mxc URI paragraph; media-id character-set paragraph) and content/server-server-api.md "Servers MUST use the server described..." paragraph.
- Validation from /work/spec: check-openapi-sources.py, check-json-schemas.py, check-event-schema-examples.py all exit 0.
