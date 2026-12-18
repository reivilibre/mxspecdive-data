---
tags:
- matrix_spec
- msc_conversion
---
matrix-spec conversion conventions:
- Mixed-version OpenAPI files (e.g. delayed_events.yaml, admin.yaml) set servers.variables.basePath.default: /_matrix/client and prefix each paths key with /v3/... or /v4/.... Rendering builds endpoint = basePath + path, so keeping old anchors requires the same concatenated path.
- API files render only via an explicit `{{% http-api spec="client-server" api="<file>" %}}` shortcode in content/ (frozen in these tasks); putting new paths in the same file as the existing endpoints (e.g. account-data.yaml) is the way to get them rendered.
- Account data: endpoints in data/api/client-server/account-data.yaml (global + room-scoped); sync account_data entries use data/api/client-server/definitions/event_batch.yaml.
- Dumping/validating: scripts/dump-openapi.py discovers all *.yaml in data/api/client-server; check-openapi-sources.py resolves $ref inside example values too, so changing a shared event schema's required fields can break examples.
