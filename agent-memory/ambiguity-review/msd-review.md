---
tags:
- msd
- spec_dive
- workflow
---
- Spec checkout at /spec: prose content/, MatrixRTC module at content/client-server-api/modules/matrixrtc.md; no canPublish/LiveKit defined there, no changelogs entry for MSC4195/4595.
- Write ambiguity outputs to /work/out/ambiguities.toml; every entry needs resolved = false; quotes must be exact substrings of /work/msc.md (may span wrapped lines).
- MSC4108 reviewed 2026-12-18 (28 entries; no earlier review IDs, slugs invented fresh). Spec now has OAuth 2.0 API, device authorisation grant (v1.18) and GET /_matrix/client/v1/auth_metadata in content/client-server-api/_index.md (~l.1770-2600); it mandates dynamic client registration per flow, contradicting MSC4108's "either dynamic or static client_id".
- Validation tip: python3 tomllib + regex with whitespace-collapsed quotes (long msc.md lines are 1-3 KB wide; use sed -n to see them unfiltered).
