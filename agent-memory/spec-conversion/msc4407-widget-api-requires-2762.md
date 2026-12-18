---
tags:
- msc_conversion
- matrix_spec
---
MSC4407 (sticky events widget-api) → requires-only conversion.
- The matrix-spec checkout has NO widget API at all (MSC2762 is absent: no `send_event` widget action, no `m.widget` state event, no `m.send.*`/`m.receive.*` client-provided capabilities, no `widget` strings in data/). Widget-API MSCs cannot be converted until MSC2762 lands; write `requires = [2762]`.
- MSC4354 (sticky events primitive) IS in the spec (module content/client-server-api/modules/sticky_events.md, `PUT /rooms/.../send/...` `sticky_duration_ms` query param, `/sync` `sticky` batch, `unsigned.sticky_duration_remaining_ms`), so it is not a dependency.
