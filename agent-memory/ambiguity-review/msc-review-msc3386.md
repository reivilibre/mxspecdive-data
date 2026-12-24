---
tags:
- msc_review
- msd
- spec_dive
- msc3386
---
- MSC3386 (Unified Join Rules: drop `join_rule`, rename `allow` -> `allow_join`, add `allow_knock`, `m.any`) reviewed 2026-12-24: 8 entries in /work/out/ambiguities.toml, all resolved=false, all new IDs (out/ was empty, no previous.toml). 2 high: no room version named; replacement auth rules for absent `join_rule` not stated (all current versions branch on `join_rule` and reject otherwise). 4 medium: m.any duplicates/malformed entries; whether invite-only room without allow_knock may be knocked on; no federation/evaluation procedure for allow_knock; redaction keep-list not updated for renamed keys (v8-v11 keep `allow`). 2 low: unstable name for allow_join missing; conversion scope for upgrade/non-conforming events.
- Spec state v1.20: join_rules schema /spec/data/event-schemas/schema/m.room.join_rules.yaml requires `join_rule`; v8/v9 redactions keep `join_rule`,`allow` (v9), v10 `knock_restricted`; C-S restricted rooms prose content/client-server-api/_index.md ~4122-4171; S-S restricted join errors M_UNABLE_TO_AUTHORISE_JOIN/M_UNABLE_TO_GRANT_JOIN in server-server-api.md ~908-935.
- TOML quoting: description strings need escaped quotes; quotes validated as exact single-line substrings of /work/msc.md with tomllib binary mode.
