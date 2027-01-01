---
tags:
- spec_dive
- msc_review
- msc3930
- msd
---
- MSC3930 (polls push rules/notifications) reviewed: /work/out/ambiguities.toml has 6 entries, all resolved=false (out/ empty). High: poll rules (event_property_is on type m.poll.*) sit after `.m.rule.encrypted`, so in encrypted rooms m.room.encrypted matches first and the poll rules never fire; spec says clients SHOULD process push rules after decryption; MSC silent. Medium: unspecified relation to plaintext/unencrypted poll events (relies on MSC3381, polls not in spec at all); contradiction between "inserted immediately after .m.rule.encrypted"/".m.rule.room.server_acl" vs General considerations "placed at the end of each list" (override list now has .m.rule.suppress_edits after server_acl). Low: unstable event type prefix for conditions undefined (`org.matrix.msc3381.poll.*` legacy vs `org.matrix.msc3930.*` rule IDs, exact match); "no requirement" to keep rules in sync with m.room.message rules; poll request/replacement event types not covered.
- Spec v1.20: push.md L415-857 predefined rules (override list ends in `.m.rule.suppress_edits`; underride ends in `.m.rule.encrypted`); event_property_is is exact match and only m.room.encrypted is in spec — no `m.poll.*` events exist in spec; `.m.rule.reaction`/suppress_edits exist precisely because server cannot match encrypted content. `<a id>` anchors only added for some `.m.rule.*` entries.
- Tooling: code_execution sandbox lacks tomllib (stdlib version); validate output with plain `json`/regex or write quotes from splitlines; still validate exact single-line substring before writing.
