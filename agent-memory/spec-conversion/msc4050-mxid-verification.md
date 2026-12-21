---
tags:
- msc4050
- msc_conversion
- matrix_spec
---
MSC4050 (MXID verification) conversion:
- MSC names no Matrix HTTP endpoint: only a third party webserver's link-response `matrix_event` JSON; no alias entries.
- Two new generic events (non-room, non-state): data/event-schemas/schema/io.github.jucktnich.mxid_verification.{request,result}.yaml, allOf core-event-schema/event.yaml; event kinds "other".
- Unstable prefix instruction "replace the m. with io.github.jucktnich" -> stable names ARE io.github.jucktnich.*; [[unstable]] pointers "" same as event type.
- Gaps: event type for request inferred; delivery mechanism/room vs to-device unspecified; error_code not enum; field optionality as marked in MSC only.