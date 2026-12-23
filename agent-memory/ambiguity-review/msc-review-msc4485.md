---
tags:
- msc_review
- msd
- spec_dive
- msc4485
---
- MSC4485 (homeserver feature controls, `.well-known/matrix/featured`) reviewed 2026-12-23: /work/out/ambiguities.toml has 11 entries, all resolved=false (no prior review/previous.toml). IDs: no-schema-or-endpoint-definition, display-required-and-zero-means-never, display-boundary-probability, per-view-random-seed, language-matching-rules, language-deny-uses-primary-only, geo-allow-check-missing-value, missing-geo-skip-contradiction, cache-control-precedence, unstable-endpoint-switch, routing-on-which-hostname.
- Spec state: /spec v1.20 has no `featured`/MSC4485; well-known conventions in client-server-api/_index.md L419-436 (HTTPS on server-name hostname, CORS SHOULD, refs RFC 8615). No Cache-Control prose anywhere in spec.
- TOML quoting pitfall: wrapped MSC lines mean quote must be a substring of a single physical line; re-check after any edit_lines (off-by-one shifted field names).