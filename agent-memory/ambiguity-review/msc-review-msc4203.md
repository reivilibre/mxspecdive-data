---
tags:
- spec_dive
- msc_review
- msd
---
MSC4203 (to-device events to appservices) reviewed: 8 gaps in /work/out/ambiguities.toml, all resolved=false, no earlier review. Main gaps: `*` device wildcard expansion, retry after deletion, inclusive-namespace trigger/ordering, no size limit, unstable key negotiation. Spec context: /spec/data/api/application-service/transactions.yaml has no `to_device` or `ephemeral` item schema detail beyond a generic event; /spec/content/application-service-api.md has the retry rule (MUST NOT alter events within a txn ID on retries). Longest single-line quotes work because msc.md wraps at ~80 chars; never span lines.