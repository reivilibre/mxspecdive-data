---
tags:
- msc_conversion
- matrix_spec
- push_rules
---
MSC4610 (encrypted relations) conversion:
- New room message event `m.room.encrypted_relation` (own file data/event-schemas/schema/m.room.encrypted_relation.yaml + example): copies `m.room.encrypted` content (algorithm/ciphertext/sender_key/device_id/session_id), inlines core-event-schema/room_event.yaml, type enum `m.room.encrypted_relation`; all the new rules (only m.reaction and m.poll.response allowed, encrypted m.relates_to MUST be present, m.relates_to cleartext rules, backwards-compat) go in the event's description.
- This event is not listed in any content/ prose Events list (only data/ may be edited), so it won't render until a prose edit adds `{{% event event="m.room.encrypted_relation" %}}` next to `m.room.encrypted` in end_to_end_encryption.md; noted in conversion.toml.
- New default override push rule `.m.rule.encrypted_relation` (event_property_is type = m.room.encrypted_relation, actions []) only in the example rulesets: data/api/client-server/definitions/push_ruleset.yaml and data/event-schemas/examples/m.push_rules.yaml (no schema holds default rules; push.md prose untouched per task rules).
- m.poll.response (MSC3381) doesn't exist in the checkout; named only as a string in the description.
- conversion.toml: event_kind message; unstable entry for the event type (pointer ""); no alias. Blocks: decrypted-type ignore rule (e2ee "After decrypting an incoming encrypted event..." check-list intro), Olm/Megolm content paragraphs (same content + mandatory encrypted m.relates_to), relationships cleartext rule (allows encrypted-only relates_to for encrypted_relation), e2ee intro (SHOULD send as m.room.encrypted_relation, MUST still accept m.room.encrypted), push `.m.rule.encrypted` paragraph.