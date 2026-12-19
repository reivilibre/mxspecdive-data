---
tags:
- msc_conversion
---
JSON Pointers in conversion.toml `[[unstable]]` and `[[block]]` entries that name an `api` + `operation_id` are resolved relative to that operation object (the `get`/`post` map under the path), not the whole OpenAPI document. So a 200-response property is `/responses/200/content/application~1json/schema/properties/<name>`, without the `/paths/.../get` prefix. An absolute pointer fails validation as "nothing at ...".