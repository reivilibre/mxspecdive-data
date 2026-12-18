---
tags:
- spec_dive
- workflow
---
MSC4405 (deprecate emoji SAS method) reviewed 2026-12-18: 9 entries in /work/out/ambiguities.toml, slugs invented (no earlier IDs). Spec has no SAS/emoji in content/ modules? Actually SAS prose is content/client-server-api/modules/end_to_end_encryption.md lines 671-1000 (decimal/emoji methods); schema data/event-schemas/schema/m.key.verification.start$m.sas.v1.yaml (short_authentication_string enum decimal/emoji, "Must include at least decimal"). Cancel codes in m.key.verification.cancel.yaml. /spec changelog latest v1.20.
Quote pitfall: msc.md hard-wraps; quotes must include exact newlines; TOML triple-quoted strings still interpret "..." (so can't hold raw ", and raw newlines in a "..." fail). In write-to-file, "\n" ends up literal backslash-n; in TOML a single backslash-n inside "..." is a newline, so escape as \\n or use triple quotes. Validate with tomllib and `quote in msc_text`.