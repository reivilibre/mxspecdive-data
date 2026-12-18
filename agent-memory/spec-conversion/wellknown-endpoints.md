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
- support.yaml (/.well-known/matrix/support, operationId getWellknownSupport) has its Contact schema inline under paths./matrix/support.get.responses.200 (properties.contacts.items, with findable `m.role.admin`/`m.role.security` enum).
- OpenAPI YAML `servers` basePath defaults: wellknown.yaml allows http/https, support.yaml https only.
- Small enum-only schema additions (e.g. MSC4265 m.role.dpo) are a single-line enum edit + a sentence in the enum's description (reword only to append); add no [[block]] and point [[unstable]] at the enum entry with api+operation_id (pointer `/responses/200/content/application~1json/schema/properties/contacts/items/properties/role/enum/N`).
