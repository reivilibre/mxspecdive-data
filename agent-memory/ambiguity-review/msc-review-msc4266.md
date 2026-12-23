---
tags:
- msd
- msc_review
- spec_dive
- msd_review
---
MSC4266 (policies in /.well-known/matrix/support) reviewed 2026-12-23: /work/out/ambiguities.toml has 10 entries, all resolved=false, all new IDs (no previous.toml existed). IDs: no-response-schema-for-policies, authenticated-request-mechanism, unauthenticated-response-undefined, latest-consented-version-ambiguity, per-user-response-isolation (all medium); unstable-prefix-coexistence, unstable-prefix-on-authenticated-response, no-limits-on-policy-map, policy-id-and-restatement-stability, no-rate-limiting-guidance (low).
Spec state v1.20: support endpoint OpenAPI is data/api/client-server/support.yaml (200/404, GET only, contacts/support_page, notes it may not be handled by the homeserver; no `policies`, no rate-limit error); m.login.terms policy format is data/api/client-server/definitions/m.login.terms_params.yaml (policies map -> Policy ID -> {version, lang {name,url}}; opaque IDs); `m.login.terms` prose in content/client-server-api/_index.md ~1175-1296; well-known flow ~419-477. No MSC4266 text in /spec.
Quotes: msc.md is hard-wrapped; every msc.md line is a single line, so single-line quotes work (validated by any(quote in line)). Validate tomllib.loads + exact key set {id,title,category,severity,description,quote,resolved} + quote containment.
