---
tags:
- matrix_spec
- msc_conversion
---
matrix-spec conversion conventions:
- Shared event-schema fragments live in data/event-schemas/ (not schema/): moderation_policy_rule.yaml is `$ref`d by all three m.policy.rule.{user,room,server} content schemas, so it is shared: new fields there apply to all rules (describe "only used in m.policy.rule.user" if the MSC scopes them). Properties are not closed by default in event schemas, so no additionalProperties changes are needed.
- Event sub-variant examples live beside the base example as `m.<event>$<variant>.yaml` with `"$ref": "<event>.yaml"` (or core/state_event.json); e.g. m.room.member$third_party_invite.yaml, m.policy.rule.user$remote_network.yaml. check-event-schema-examples.py strips `$...` to find the schema.
- Validation: from /work/spec run `python3 scripts/check-json-schemas.py`, `check-event-schema-examples.py`, `check-openapi-sources.py` (all exit 0; output is huge, redirect to logs).
- Docs anchors used in descriptions: /appendices/#common-namespaced-identifier-grammar (Common Namespaced Identifier Grammar, 255 chars max, reverse-DNS), /appendices#glob-style-matching.
