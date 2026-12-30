---
tags:
- msc_conversion
- matrix_spec
- conventions
---
conversion.toml [[block]]/[[unstable]] `pointer` is resolved against the `$ref`-resolved but NOT `allOf`-flattened schema (unlike the Hugo-rendered "resolved" view). A property added in a shared definition (`device_keys.yaml` `dehydrated`) reached through `allOf: [$ref]` is at `.../additionalProperties/allOf/0/properties/dehydrated`, not `.../additionalProperties/properties/dehydrated`. Same for events: an `[[unstable]]` pointer into an `allOf: [{$ref: core-event-schema/event.yaml}, {...properties}]` schema is `/allOf/1/properties/...`. Also, `[[unstable]]` is only for event types/fields and endpoint paths that the MSC *adds* (e.g. a new enum value on an existing field is rejected: "unstable names are only for what the MSC adds"); a `/versions` `unstable_features` name cannot go there either. Mention such identifiers in a block instead.