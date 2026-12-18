---
tags:
- msd
- spec_dive
- workflow
---
- MSC4582 (require `m.room_versions` capability) reviewed twice; all 8 entries from the earlier review remain unresolved (MSC text unchanged) and keep their IDs in /work/out/ambiguities.toml. Core issue: client MUST NOT guess conflicts with pre-existing fallback prose in /spec content/client-server-api/_index.md ("When this capability is not listed, clients should use \"1\"..."), and OpenAPI /spec/data/api/client-server/capabilities.yaml lists m.room_versions without required/marker.
- TOML quoting pitfall: literal newlines inside a "..." string are invalid; emit quotes with \n escapes (tomllib round-trips) — exact substring of /work/msc.md works, or escape with \n. Validate quotes against /work/msc.md with tomllib.
