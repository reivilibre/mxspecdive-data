---
tags:
- msc_conversion
- matrix_spec
- msc4032
---
MSC4032 (asset collections) conversion:
- No HTTP endpoints; 7 new events only (2 account-data, 4 state, 1 message). Shared asset structures live as definitions in data/api/client-server/definitions/ (asset.yaml, asset_attribution.yaml, asset_collection.yaml, asset_model_info.yaml, asset_script_info.yaml, collection_list_entry.yaml) and event schemas $ref them via ../../api/client-server/definitions/... (valid in both check scripts and Hugo site.Data resolution).
- `m.repository_room.featured_collection` `order` copies m.space.child order: pattern ^[\x20-\x7E]+$ (one char minimum, so "" example fails) and maxLength 50.
- Asset `info` differs per asset_type; MSC gives no discriminated schema, so info is left a generic object with description in the schema (noted).
- Minimise risk: run check-json-schemas.py / check-event-schema-examples.py / check-openapi-sources.py from /work/spec; all must exit 0.
