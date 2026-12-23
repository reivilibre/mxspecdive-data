---
tags:
- spec_dive
- msc_review
- search
- msc4228
---
MSC4228 (search redirection via 403 M_FORBIDDEN on POST publicRooms) reviewed 2026-12-23: /work/out/ambiguities.toml has 6 entries, all resolved=false (out/ empty; no earlier review). IDs: forbidden-response-indistinguishable-from-server-filtering (high), affected-endpoints-omit-get-variants (medium: GET /publicRooms has same filter and is excluded by MSC), proxy-requirement-versus-replace-option (medium), no-guidance-on-rendering-error-text-safely (medium), server-internal-details-vulnerable-to-probing (low), openapi-schemas-not-updated (low). MSC only affects POST /_matrix/client/v3/publicRooms and POST /_matrix/federation/v1/publicRooms. Quote substring validation passed against /work/msc.md lines.
