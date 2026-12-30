---
tags:
- msc_conversion
- matrix_spec
---
MSC2813 (Widget API error handling and validation) — converted normally (not requires-only).
- The widget API (MSC2762) IS now in /work/spec: `data/api/client-server/widget.yaml` (4 `post` operations under `/widget/fromWidget/*` and `/widget/toWidget/*`, operationIds `widgetFromWidgetSendEvent`, `widgetFromWidgetReadEvents`, `widgetToWidgetSendEvent`, `widgetToWidgetUpdateState`) plus `definitions/widget_capabilities.yaml`. No widget prose exists under content/; the API is described only by those OpenAPI descriptions.
- Earlier requires-only notes for widget MSCs (MSC3869/MSC4407/etc.) are superseded: check for `data/api/client-server/widget.yaml` before assuming MSC2762 is absent.
- BUT only the widget messaging API was absorbed: the MSC2762 *widget definition* is nowhere (`m.widget` state event, `transports`, `$matrix_widget_id`, `waitForIframeLoad`, postMessage transport). widget.yaml is not rendered in any content/ page (no `api="widget"` shortcode), widget_capabilities.yaml is referenced by nothing, and no prose mentions widgets. MSCs that extend the widget definition (MSC3009 `transports`, MSC2872 `title`) still need `requires = [2762]`.