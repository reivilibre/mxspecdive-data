---
tags:
- msd
- spec_dive
- workflow
---
- MSC4161 (crypto terminology for non-technical users) reviewed 2026-12-18 against /work/previous.toml (16 earlier entries, IDs kept). Final /work/out/ambiguities.toml has 17 entries; previous resolved=true kept for reset-confirmation-login-error, reset-leaves-no-recovery-key; added verification-withdrawal-mechanism resolved=true; new entry key-storage-backup-enabled-preference (medium, undefined-behaviour, quote "Allow key storage") about the m.key_backup account data preference and backup-version reuse after a reset.
- Spec state: /spec v1.20 already has MSC4147 (changelog v1.15) and MSC4153 recommendations (changelog v1.18, end_to_end_encryption.md ~lines 22-80); backup decryption key rename note ~1411; key backup enabled preference v1.19 (m.key_backup account data ~1464); soft logout rules _index.md ~660-682; secrets module modules/secrets.md. No m.secret_storage.*/m.cross_signing.* event schema files.
- TOML pitfalls: `resolved` must appear inside the [[ambiguity]] table before any [ambiguity.anchor]/[ambiguity.advice] sub-table header (after it becomes nested into the sub-table, not the ambiguity); put it right after severity/description. Quotes from blockquotes in /work/msc.md need `re.sub(r'\s+',' ',text).replace(' > ',' ')` normalisation to be exact substrings. Validate with tomllib and required key set {id,title,category,severity,description,quote,resolved} + extra anchor/advice tables.