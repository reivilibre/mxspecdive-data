---
tags:
- msc_conversion
- matrix_spec
---
- Moving an existing path key between v3 and a new version in the same OpenAPI file: follow admin.yaml / delayed_events.yaml — set servers.variables.basePath.default to `/_matrix/client` and prefix path keys with `/v3/...` or `/v1/...`. Anchor/section ids just use the path key, so existing anchors (e.g. put_matrixclientv3roomsroomidredacteventidtxnid) are unchanged.
- conversion.toml `[[block]]` is for changes to things that already exist without the MSC; a new endpoint's own behaviour (rate limiting, counting) goes in its description, not in blocks.
- content/ is off-limits for conversions; if a new endpoint should render under a section, an existing api file already included by a shortcode in that section can host it (no new file needed).