---
tags:
- msc_conversion
- matrix_spec
- push_rules
---
Push rules (MSC3664 conversion, reusable for push-rule MSCs):
- Condition schema: data/api/client-server/definitions/push_condition.yaml (properties kind/key/pattern/is/value, no oneOf; ref'd from push_rule.conditions and pushrules.yaml PUT setPushRule requestBody conditions.items).
- Default rules (`.m.rule.*`) are NOT in any schema: they live as prose + JSON blocks in content/client-server-api/modules/push.md ("Predefined Rules" / "Default Override Rules"); mirror any default-rule change into the examples in definitions/push_ruleset.yaml and data/event-schemas/examples/m.push_rules.yaml.
- Capabilities: capabilities.yaml inline capability properties; support-detection hints belong in blocks.
- Validation from /work/spec: check-openapi-sources.py, check-json-schemas.py, check-event-schema-examples.py all exit 0.
