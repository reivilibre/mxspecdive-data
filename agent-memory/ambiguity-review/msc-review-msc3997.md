---
tags:
- msc_review
- msc3997
- spec_dive
---
MSC3997 (add timestamp massaging `ts` to `/createRoom`) reviewed 2026-12-24: 11 entries in /work/out/ambiguities.toml, all resolved=false, new IDs (no previous.toml). High: scope of "primordial events" undefined (createRoom also makes invites, `m.room.third_party_invite` from invite_3pid, initial_state, alias event); `ts` parameter has no type/range/errcode; enforcement of AS-only restriction (as_token) and what a normal client gets unspecified. Medium: unstable `org.matrix.msc3997.ts` name vs stable `ts`; create_room.yaml OpenAPI not updated (note `ts` is also undocumented in room_send/room_state/delayed_events OpenAPI); no bounds on future/past timestamps (sticky expiry uses origin_server_ts). Low: no-txn retry behaviour, federation receipt of old timestamps, absent/empty `ts`, `.stable` flag convention not defined in spec's versions.yaml, unstable feature flag name.
Spec v1.20 context: content/application-service-api.md L392-426 "Timestamp massaging" (`ts` valid only on /send, /state, /delayed_event; `ts` defined only in prose, not in OpenAPI); create_room.yaml L20-291 (event order list, responses 200/400/403, no query params at all).