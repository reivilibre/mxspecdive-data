---
tags:
- msd
- spec_dive
- workflow
---
- MSC4582 (require `m.room_versions` capability) reviewed 2026-12-18: 8 entries in /work/out/ambiguities.toml (slugs invented; no earlier IDs in workspace). Core issue: client MUST NOT guess conflicts with pre-existing fallback prose in /spec content/client-server-api/_index.md ~line 2951 ("When this capability is not listed, clients should use \"1\"..."), and OpenAPI /spec/data/api/client-server/capabilities.yaml lists m.room_versions without required/marker.
- TOML quoting pitfall: literal newlines inside a "..." string are invalid; write long quotes on one line (collapse whitespace) — matched against /work/msc.md with whitespace collapsed. Also recompute padding around quotes exactly.
- Several duplicate quote values in different blocks are fine; check quotes with whitespace-collapse regex against /work/msc.md before finishing.
