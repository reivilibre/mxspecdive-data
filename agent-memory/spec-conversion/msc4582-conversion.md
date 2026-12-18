---
tags:
- matrix_spec
- msc_conversion
- capabilities
---
matrix-spec conversion for MSC4582:
- Capabilities endpoint schema: data/api/client-server/capabilities.yaml (inline schema under paths./capabilities.get.responses.200, no shared definition file).
- Capabilities prose lives in content/client-server-api/_index.md under "## Capabilities negotiation" and "### `...` capability" subsections (one per capability, not separate files).
- No aliases needed for this kind of MSC (MSC4582 has no unstable prefix, only makes m.room_versions required).
- Validating a single OpenAPI file ad hoc: refs `#/components/schemas/*` need components resolved before jsonschema validation; scripts/check-openapi-sources.py exists but run from within scripts/ dir with helpers.py on path.
