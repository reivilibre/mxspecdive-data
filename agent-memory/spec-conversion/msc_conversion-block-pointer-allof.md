---
tags:
- msc_conversion
- matrix_spec
- conventions
---
conversion.toml [[block]]/[[unstable]] `pointer` for an api operation is resolved against the `$ref`-resolved but NOT `allOf`-flattened operation (unlike the Hugo-rendered "resolved" view). A property added in a shared definition (`device_keys.yaml` `dehydrated`) reached through `allOf: [$ref]` is at `.../additionalProperties/allOf/0/properties/dehydrated`, not `.../additionalProperties/properties/dehydrated`.
