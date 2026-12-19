---
tags:
- msc_conversion
- matrix_spec
- msc4296
---
matrix-spec conversion for MSC4296 (mentions for device IDs):
- `m.mentions` is only `data/api/client-server/definitions/m.mentions.yaml`, rendered via `{{% definition path="api/client-server/definitions/m.mentions" %}}` in content/client-server-api/modules/mentions.md; event schemas never `$ref` it.
- `[[unstable]]` supports only event+pointer or api+operation_id+pointer, so a field on a shared definition (like m.mentions.device_ids) cannot be recorded there; note the unstable name (de.gematik.msc4296.device_ids) in notes.
- Map-from-user-ID-to-array convention (cf. m.direct.yaml): type object, patternProperties "^@" with x-pattern-format mx-user-id, inner type array/items type string; no additionalProperties:false.
- OR-combining rule for m.mentions properties added as a [[block]] anchored to "`m.mentions` is defined as follows:" in mentions.md.
- Validation: check-json-schemas.py, check-openapi-sources.py, check-event-schema-examples.py all exit 0.