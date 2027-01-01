---
tags:
- msc_conversion
- matrix_spec
---
MSC4407 (sticky events widget-api) → requires-only conversion.
- The widget *messaging* API from MSC2762 later landed (`data/api/client-server/widget.yaml`, `widget_capabilities.yaml`), but the widget *definition* (the `m.widget` state event, URL templating) is still absent. MSCs editing the widget definition (e.g. MSC2774's URL template variable) still need `requires = [2762]`; check for `m.widget` before assuming.
- MSC4354 (sticky events primitive) IS in the spec (module content/client-server-api/modules/sticky_events.md, `PUT /rooms/.../send/...` `sticky_duration_ms` query param, `/sync` `sticky` batch, `unsigned.sticky_duration_remaining_ms`), so it is not a dependency.
