---
tags:
- matrix_spec
- msc_conversion
- msc4000
---
MSC4000 (forwards fill) conversion:
- New federation endpoint GET /_matrix/federation/v1/forwards_fill/{roomId} added to data/api/server-server/backfill.yaml (not a new file: that file is what content/server-server-api.md's "Backfilling and retrieving missing events" http-api shortcode renders; new files would not render without a prose edit, which is out of scope).
- It uses the same servers.variables.basePath defaults as its neighbours (/ _matrix/federation/v1); operationId `forwardsFill`; response schema $ref definitions/unlimited_pdu_transaction.yaml; parameters roomId, from_event_id (array[string]), limit (integer, required).
- Parameters from the MSC table: the parameter names and types follow the MSC table exactly (`from_event_id` is an array of strings).
- Unstable path is /_matrix/federation/org.matrix.msc4000/forwards_fill/{roomId} (prefix replaces v1, not under unstable/), so the alias uses that.
- Unquoted YAML example `- $abc123:matrix.org` parses fine as a string (plain scalar starting with $), no quotes needed.
- The 404 M_UNRECOGNIZED response was added based on the MSC's unstable-prefix support-detection guidance.
