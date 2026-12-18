---
tags:
- matrix_spec
- msc_conversion
---
matrix-spec well-known endpoints:
- CS well-known files live in data/api/client-server/{wellknown,support,policy_server}.yaml with servers basePath `/.well-known`; path key is `/matrix/<name>` (e.g. `/matrix/support`), operationId like `getWellknownSupport`. Shared response schemas go under data/api/client-server/definitions/wellknown/<name>.yaml.
- Prose shortcode in content/client-server-api/_index.md at ~line 473: `{{% http-api spec="client-server" api="wellknown" %}}` (one per api). New API file without a shortcode is still validated by dump-openapi.py/test scripts.
- Endpoint anchor in rendered page: lower(method) + hugo anchorize(basePath+path).
- New files must be `git add -N`'d for the pipeline diff.
