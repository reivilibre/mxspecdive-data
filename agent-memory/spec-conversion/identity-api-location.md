---
tags:
- identity_api_location
- matrix_spec
- msc_conversion
---
Identity APIs live in data/api/identity/ as v2_<name>.yaml (basePath /_matrix/identity/v2, spec name "identity" in http-api shortcode), rendered from content/identity-service-api.md (a single page, shortcode per file, not under modules/). Lookup creds are `accessTokenBearer` from data/api/identity/definitions/security.yaml. There is no v1 identity API in the spec (removed in v1.1 per MSC2713), so MSCs naming `/_matrix/identity/api/v1/...` endpoints map onto the existing v2 files and are edited in place; conversion.toml endpoint blocks use `api = "identity"`.
