---
tags:
- msc_review
- spec_dive
- msc4283
---
MSC4283 (Ignore vs Block terminology, definitions-only, no unstable prefix) reviewed 2026-12-23: 10 new entries in /work/out/ambiguities.toml, all resolved=false (no earlier review). Medium: client-side block undefined; block cannot be enforced for users already in a room (events authorised by sender's hs); block vs ignore indistinguishable for messages (only OTK claim refusal differs); no error/status for refused /keys/claim; block error codes/statuses unspecified (spec has M_INVITE_BLOCKED only for invite_permission); block scope across actions unstated. Low: UI terminology SHOULD vs disclosure security note; block disclosed without target consent; depends on nonexistent MSC4270 glossary and doesn't edit existing ignore_users/blocked wording; placeholder text has no schema. Relevant spec modules: ignore_users.md (m.ignored_user_list), invite_permission.md (m.invite_permission_config, M_INVITE_BLOCKED), moderation_policies.md, policy_servers.md, server-server-api.md §Policy Servers.