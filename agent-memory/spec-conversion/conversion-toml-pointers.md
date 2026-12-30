---
tags:
- msc_conversion
---
JSON Pointers in conversion.toml `[[unstable]]` and `[[block]]` entries that name an `api` + `operation_id` are resolved relative to that operation object (the `get`/`post` map under the path), not the whole OpenAPI document. So a 200-response property is `/responses/200/content/application~1json/schema/properties/<name>`, without the `/paths/.../get` prefix. An absolute pointer fails validation as "nothing at ...".
`[[unstable]]` can only target an event schema (`event` + pointer) or an operation object (`api` + `operation_id` + pointer). A field in a standalone `data/api/.../definitions/*.yaml` schema that no event inlines (e.g. application-service `registration.yaml` `namespaces`) is unreachable by pointer: the validator reports "nothing at ...". Record the unstable name in `notes` instead.
