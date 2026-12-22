---
tags: {}
---
- Spec checkout at /spec (content/, data/api/, data/event-schemas/), not /work/spec. Output /work/out/ambiguities.toml; every entry ends with `resolved = false`; quotes must be exact substrings of /work/msc.md (wrapped ~80 cols: keep the \n and the leading indentation of continuation lines). Validate with python3 tomllib + substring check.
- Widget API is not yet in the spec (no fromWidget/capabilities prose in /spec); RTC transports endpoint is in content/client-server-api/modules/matrixrtc.md and data/api/client-server/rtc.yaml (returns `transports`, not MSC4519's `rtc_transports`).
- Key verification lives in content/client-server-api/modules/end_to_end_encryption.md; secrets/4S in content/client-server-api/modules/secrets.md; OpenAPI client-server under data/api/client-server/.
- MSC4573 reviewed 2026-12-22: 10 ambiguities; spec account data module at content/client-server-api/modules/account_data.md; standard error object requires `errcode` + `error` (content/client-server-api/_index.md ~L57-81).