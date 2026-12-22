---
tags:
- msd
- spec_dive
- workflow
- msd_review
---
MSC4456 (harms taxonomy) reviewed 2026-12-22: /work/out/ambiguities.toml has 9 entries (3 medium: registry-vs-appendix contradiction, disjoint-version-range support rule, response-side ambiguity for unknown/custom identifiers; 6 low: custom-id pairing format, unstable prefix depth, no schema/field name, non-normative categories/titles, m.other, locale/display). All resolved=false, all new IDs (no previous.toml).
Spec state v1.20: no MSC4456 or MSC4518 text; Common Namespaced Identifier Grammar at content/appendices.md L421-447 (`m.` reserved, max 255 chars, reverse DNS for custom); Policy Servers at content/server-server-api.md L1366-1505 (invalid signature => soft fail, not auth-rule failure); federation PDU checks L456-481. No `m.*` harm schema anywhere.