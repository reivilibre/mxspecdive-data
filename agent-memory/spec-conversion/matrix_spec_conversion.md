---
tags:
- matrix_spec
- msc_conversion
---
Matrix spec conversion tasks (e.g. MSC4514):
- OpenAPI lives in /work/spec/data/api/{client-server,server-server}/ and is rendered through `{{% http-api spec="..." api="..." %}}` shortcodes in content/client-server-api/modules/*.md and content/server-server-api.md.
- Error schema: data/api/client-server/definitions/errors/error.yaml; from server-server files reference via `../client-server/definitions/errors/error.yaml`.
- Existing 413 responses (media) put a M_TOO_LARGE example and schema ref inside a "413" response; no x-addedInMatrixVersion / changelog entries to add.
- After any YAML edit, validate with yaml.safe_load; check that the added response landed under the intended operation (path key format differs between files, e.g. "/devices/{deviceId}" vs "/send/{txnId}").
- Standard error response anchor is /client-server-api/#standard-error-response; size limits anchor is /client-server-api/#size-limits in client-server-api/_index.md.
- Validation scripts (CI checks, all must exit 0): `python3 scripts/check-json-schemas.py`, `scripts/check-event-schema-examples.py`, `scripts/check-openapi-sources.py`.
- content/server-server-api.md section "## EDUs" is around line 716.
- Spec repo has no vendored MSC4388/rendezvous support yet (as of this commit).