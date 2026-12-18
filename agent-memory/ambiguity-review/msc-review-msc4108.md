---
tags:
- spec_dive
- workflow
- msd
---
- MSC4108 (OAuth sign-in QR, depends on MSC4388) reviewed 2026-12-18: 41 entries in /work/out/ambiguities.toml, 28 IDs kept from /work/previous.toml (5 marked resolved), 13 new gaps. Spec state: /spec v1.20 has OAuth 2.0 device authorisation flow (content/client-server-api/_index.md ~1935-2070) and cross-signing (modules/end_to_end_encryption.md ~1003); MSC4388 itself is not in /spec.
- MSC4108 quote pitfall: message-reference tables are raw HTML inline, so valid quotes include `<code>...</code>` etc. (e.g. "Present if and only if <code>m.megolm_backup.v1</code> is present."); validate quotes with whitespace-collapsed regex (and `.replace(' > ',' ')` for blockquotes) against msc.md.