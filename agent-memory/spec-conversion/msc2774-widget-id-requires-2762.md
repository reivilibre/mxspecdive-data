---
tags:
- msc_conversion
- matrix_spec
- msc2774
---
MSC2774 (expose the widget ID to the widget via a `$matrix_widget_id` URL template variable) → requires-only conversion: `requires = [2762]`.
- The widget *messaging* API from MSC2762 IS in the checkout (`data/api/client-server/widget.yaml`, `definitions/widget_capabilities.yaml`), but the widget *definition* (the `m.widget` state event with its URL, `$matrix_room_id`-style template variables) is not anywhere in data/ or content/. Any MSC that edits the widget definition or its URL templating needs MSC2762 first.
- The spec has no prose at all about widget URL construction, so no `[[block]]` text can be placed for these either.
