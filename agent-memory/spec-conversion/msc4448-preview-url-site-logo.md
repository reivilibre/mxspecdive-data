---
tags:
- msc4448
- msc_conversion
- matrix_spec
---
MSC4448 (URL preview site logos):
- Extends existing GET /_matrix/client/v1/media/preview_url (data/api/client-server/authed-content-repo.yaml, operationId getUrlPreviewAuthed); deprecated v3 preview_url in content-repo.yaml left untouched.
- Added optional query param `include` (array of strings, stable value `matrix:site_logo`; unstable `msc4448_include=msc4448:site_logo`) and response props `matrix:site_logo` (mxc URI) + `matrix:site_logo:size` (int64), plus example keys.
- getUrlPreviewAuthed parameter index for `include` is 2 (url, ts, include).
- No new endpoint/event; [[unstable]] uses api+operation_id pointers into resolved operation (/parameters/2 and response schema properties with `matrix:site_logo` — note JSON Pointer needs no escaping for `:`).
- [[block]]s on /parameters/2 (conditional inclusion) and /responses/200 (logo downloaded like og:image).
- Validation scripts: check-openapi-sources.py, check-json-schemas.py, check-event-schema-examples.py all exit 0.
