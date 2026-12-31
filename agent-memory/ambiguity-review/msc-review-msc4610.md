---
tags:
- spec_dive
- msc_review
- msd
- msc4610
---
MSC4610 (encrypted relations) reviewed 2026-12-31: /work/out/ambiguities.toml has 11 entries, all resolved=false (no previous.toml). Highest-impact: m.relates_to MUST be in encrypted payload and MUST NOT be cleartext for m.reaction, which conflicts with c-s spec "Forming relationships between events" (`_index.md` ~L3707-3719: must be cleartext; payload ignored) and breaks server /relations + bundled aggregation (relations.yaml selects by cleartext). Spec has no m.room.encrypted_relation or msc4610 anywhere. Push: .m.rule.encrypted is an underride rule (push.md ~L840); event_property_is exists v1.7. Room auth redaction algorithm keeps `type` of redacted events (fragments/v11-redactions.md). Power levels: c-s spec says levels governed purely by events/events_default/state_default; alt text says a flag would need room version.