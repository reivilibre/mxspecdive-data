---
tags:
- matrix_spec
- msc_conversion
- capabilities
- error_codes
---
matrix-spec conversion for MSC4582 and other capability-related MSCs:
- Capabilities endpoint schema: data/api/client-server/capabilities.yaml (inline schema under paths./capabilities.get.responses.200, no shared definition file).
- Capabilities prose lives in content/client-server-api/_index.md under "## Capabilities negotiation" and "### `...` capability" subsections (one per capability, not separate files).
- Error code list is prose in content/client-server-api/_index.md: "#### Common error codes" and "#### Other error codes" (alphabetical definition lists, link target #other-error-codes). New error codes go in via a [[block]] quoting a neighbouring paragraph (quote can be multi-line exact text).
- Shared error response schema data/api/client-server/definitions/errors/error.yaml is just {errcode: string, error: string}; error codes are never enums, so per-endpoint error-code behaviour is expressed by adding a response (new status code) or a [[block]] pointing at /responses/<code>.
- scripts/check-*.py can be run from the repo root: `python3 scripts/check-openapi-sources.py`.
