---
tags:
- spec_dive
- workflow
- msd
---
MSC4405 (deprecate emoji SAS method) reviewed 2026-12-18: /work/out/ambiguities.toml has 13 entries, all resolved=false. Kept 8 ids from previous.toml (no-spec-text-changes, unclear-deprecated-meaning, emoji-only-peer-interop, compat-with-older-clients-recorded, emoji-still-shown-by-emitter, decimal-presentation-not-changed, translations-data-disposition, interaction-with-msc4404) and added 5 (no-removal-timeline, no-security-considerations-analysis, no-in-person-exemption, no-wire-signal, no-message-to-offer-request). Spec SAS prose is content/client-server-api/modules/end_to_end_encryption.md; schema data/event-schemas/schema/m.key.verification.start$m.sas.v1.yaml; verification request/ready `methods` has no enum. /work/msc.md lines are hard-wrapped; quotes must include exact newlines. Validate with tomllib and `quote in msc`.
