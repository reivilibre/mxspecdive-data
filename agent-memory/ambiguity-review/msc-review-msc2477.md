---
tags:
- spec_dive
---
- MSC2477 (user-defined ephemeral events in rooms) reviewed 2026-12-22: /work/out/ambiguities.toml has 22 entries (2 high, 10 medium, 10 low), all resolved=false, all new IDs (no /work/previous.toml). Two high: contribution to federation is contradictory (top-level fields added to EDU schema vs. `edu_type: m.user_defined` nested `content` shape) — no wire shape defined; and the built-in vs user-defined EDUs not clearly distinguishable. Other gaps: no EDU size/rate limits; unstable prefix (`org.matrix.msc2477.`) vs stable `v1` path inconsistency; `/sync` ephemeral rows get `sender`/`origin_server_ts` optionally but no schema, and example shows `event_id` although EDUs have none; `ephemeral` power_levels keys absent from room auth rules for power_levels updates; no provenance/signature check for federated `sender`/`origin`; online-delivery/sync ring-buffer semantics undefined.
- Quotes validated with whitespace-collapsed substring against /work/msc.md (hard-wrapped file; `re.sub(r'\s+',' ',...)` both sides).
- Spec state v1.20: `edu.yaml` only has `edu_type`/`content`; `m.room.power_levels.yaml` has no ephemeral keys; `sync.yaml` `ephemeral` allOf event_batch (core event schema, requires type+content, no sender/ts); `room_send.yaml` is the comparison endpoint; appservice `receive_ephemeral` exists (v1.13).
