---
tags:
- msd
- spec_dive
- workflow
---
- MSC4514 (EDU size limit 65536 bytes) reviewed 2026-12-18: 12 entries in /work/out/ambiguities.toml (slugs invented; no earlier IDs in workspace). Key gaps: per-EDU vs whole-transaction scope, canonical JSON byte counting (UTF-8, signing envelope), undefined client/federation failure modes for oversized EDUs and to-device batches, undefined `/send` splitting after 413 (txnId reuse, atomicity), 413`M_TOO_LARGE` only SHOULD, receiver policy for oversized EDUs (413 vs ignore), backwards-compat transition, unspecified target adjustment.
- Spec state: /spec v1.19/v1.20 has no EDU size limit; `M_TOO_LARGE` defined once in client-server/_index.md (~line 263); 413 only in content-repo docs; /send OpenAPI (/spec/data/api/server-server/transactions.yaml) has no 413 response; EDU schemas (/spec/data/api/server-server/definitions/event-schemas/*.yaml, edu.yaml) have no maxLength/maxItems constraints.
- Pitfall this run: after `write`, every block somehow lacked the trailing `resolved = false` line (validation caught it). Fixed by appending `resolved = false` after each `advice = ...` line; always validate with tomllib + exact key set {id,title,category,severity,description,quote,advice,resolved} and whitespace-collapsed quote substring check against /work/msc.md.
