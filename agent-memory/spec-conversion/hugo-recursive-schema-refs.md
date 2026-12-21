---
tags:
- matrix_spec
- msc_conversion
---
The site's `layouts/_partials/json-schema/resolve-refs.html` eagerly resolves `$ref` with no cycle guard, and no existing data schema self-references. A recursive JSON Schema `$ref` (e.g. a chunk schema referenced by its own items) works in the check-*.py scripts (jsonschema `referencing` handles cycles) but could recurse forever when Hugo renders an event shortcode. Note any recursion you add in conversion.toml notes.