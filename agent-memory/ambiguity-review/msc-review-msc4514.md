---
tags:
- msd
- spec_dive
- workflow
---
- MSC4514 (EDU size limit 65536 bytes) re-reviewed 2026-12-18 against unchanged MSC text: /work/out/ambiguities.toml has 17 entries, all resolved=false. Kept all 12 IDs from the prior review and added 5 (edu-format-measurement-unclear, no-schema-assistance, not-applicable-edu-producing-endpoints, unstable-prefix-none-for-federation, m-too-large-shared-common-code).
- Spec state v1.20: no EDU size limit; `M_TOO_LARGE` is already a common client-server error code (~_index.md line 263); 413 is documented only for content repository; `PUT /_matrix/federation/v1/send/{txnId}` (data/api/server-server/transactions.yaml) has no 413 response and EDU schemas (data/api/server-server/definitions/edu.yaml, event-schemas/*.yaml) have no size constraints. MSC4513/4514 absent from changelog.
- Pitfall: canonical JSON is defined in appendices as UTF-8, so don't report encoding as unanswered; measure-format (which object, signatures excluded, inclusive bound) is the remaining gap.
- TOML pitfall: ensure `resolved = false` is the last key of each block; validate with tomllib, exact key set {id,title,category,severity,description,quote,advice,resolved}, and whitespace-collapsed quote substring against /work/msc.md.
