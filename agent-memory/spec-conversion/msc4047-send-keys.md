---
tags:
- matrix_spec
- msc_conversion
---
matrix-spec conversion for MSC4047 (Send Keys):
- New state event data/event-schemas/schema/m.room.send_key.yaml (inline core-event-schema/state_event.yaml; content is an unconstrained keyID->base64 map via `patternProperties: "":`), and to-device event m.send_key.yaml under schema/ with example states `$ref: core/event.json`, not a new API endpoint.
- MSC targets a future room version; no schema for a new room version, so auth/redaction rule changes are [[block]]s on the v10/v11/v12 prose. [[block]] quote must match contiguous source text exactly (leading spaces count); watch that v12 rules are renumbered vs v10/v11.
- MSC4046 (/make_pdu, /send_pdu) endpoints are not in the spec and were left unmodelled; recorded in notes rather than requires.
- Validation: check-openapi-sources.py, check-json-schemas.py, check-event-schema-examples.py from /work/spec, all exit 0.
