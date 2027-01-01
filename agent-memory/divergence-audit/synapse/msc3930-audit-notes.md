---
tags:
- audit
- synapse
- msc3930
---
MSC3930/Synapse audit (HEAD e223e522, Jan 2027): implemented in `rust/src/push/base_rules.rs` — override `.org.matrix.msc3930.rule.poll_response` (line 307, last of BASE_APPEND_OVERRIDE_RULES) and four underride `.org.matrix.msc3930.rule.poll_{start,end}{,_one_to_one}` (lines 710-766, appended at end of BASE_APPEND_UNDERRIDE_RULES). They use `event_match` on legacy `org.matrix.msc3381.poll.*` type strings, not the stable `m.poll.*` / `event_property_is` from the MSC. Gated by `experimental_features.msc3381_polls_enabled` (synapse/config/experimental.py:159, default false), filtered in `rust/src/push/mod.rs:616` (`rule.rule_id.contains("org.matrix.msc3930")`), plumbed via synapse/storage/databases/main/push_rule.py:126. No stable support. MSC3932 room-version exemption is satisfied trivially (no RoomVersionSupports condition). Pitfall: a quote copied from /work/msc.md must include the hard line break inside the paragraph, since quotes are matched against the raw file.