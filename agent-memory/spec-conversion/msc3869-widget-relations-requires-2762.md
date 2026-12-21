---
tags:
- msc_conversion
- matrix_spec
---
MSC3869 (widget read event relations) → requires-only conversion: `requires = [2762]`.
- The matrix-spec checkout has NO widget API at all (MSC2762 is absent: no widget module/schemas, no `m.receive.event`/`m.receive.state_event` capabilities, no `fromWidget` action schemas). All widget-API MSCs need `requires = [2762]` until it lands; note that `m.receive.*` capabilities are client-provided per MSC2762, not server capabilities in `/capabilities`.
- MSC2675 (relations API) and MSC3715 (`dir` conventions) ARE in the spec, so they are not dependencies. MSC3869 adds only a `read_relations` widget action; no spec files edited.
- Same disposition for MSC2871 (`notify_capabilities` toWidget action). The spec also has no `supported_versions` list, so the MSC's `org.matrix.msc2871` marker cannot be placed.