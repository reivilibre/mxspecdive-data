---
tags:
- audit
- synapse
---
Synapse push-rules layout (commit 5c580eb4, Dec 2026): base rules are in `rust/src/push/base_rules.rs` (BASE_APPEND_OVERRIDE_RULES / BASE_APPEND_UNDERRIDE_RULES; rule IDs are prefixed `global/<template>/.<id>`). Experimental rules are filtered out in `rust/src/push/mod.rs` `FilteredPushRules::iter` (each MSC has a bool arg to `FilteredPushRules.py_new`, plumbed from `synapse/storage/databases/main/push_rule.py` `filter_push_rules`, config in `synapse/config/experimental.py`). Evaluator conditions live in `rust/src/push/evaluator.rs` `match_condition` + serde `KnownCondition` in `rust/src/push/mod.rs`. `content.body` for extensible events is computed in `synapse/push/bulk_push_rule_evaluator.py` `_flatten_dict`. Room-version push feature flags: `msc3931_push_features` in `rust/src/room_versions.rs`. Unstable `/versions` features: `rust/src/handlers/versions.rs` `UnstableFeatureMap`.
