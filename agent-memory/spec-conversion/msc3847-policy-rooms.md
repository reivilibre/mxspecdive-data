---
tags:
- msc3847
- msc_conversion
- matrix_spec
---
MSC3847 (ignoring invites with policy rooms):
- Adds account-data event `m.policies` (new file data/event-schemas/schema/m.policies.yaml, inline content, `$defs` for the `Policies` object) and state event `m.policy.rule.event` (like m.policy.rule.user, content `$ref` ../moderation_policy_rule.yaml).
- MSC2313 policy rooms/m.ban already in spec (moderation_policies.md), so no `requires`.
- MSC leaves "list of rooms" plural in the Policies table but gives a single object; schema uses one object -> noted.
- Quote for a paragraph from prose must be exact text including line breaks: collapsed to contiguous lines, wrapping matters.