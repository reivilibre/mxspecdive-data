---
tags:
- msc_review
- msc2375
- spec_dive
- msd
---
MSC2375 (appservice `invite_room_state`, reviewed 2026-12-25): /work/out/ambiguities.toml has 7 entries, all resolved=false, new IDs (no previous.toml). 4 medium: which AS deliveries get it (transaction push, `?user_id=` interposition, `/sync`, legacy route) and namespace-interest/opt-in/federated scope; event format on the wire (client event vs PDU) and where an AS-side copy comes from; no duty to validate/prune forwarded state to the `StrippedState` schema or trust model for an AS gating on it; no list of required state events (`m.room.create`) or size/count limits. 3 low: non-`invite` membership transitions (knock/leave/ban state), stability across transaction retries, no unstable prefix/feature flag or transaction schema.
- Spec v1.20 context: AS transaction `events` `$ref` client_event.yaml (transactions.yaml L68-72); AS registration/interposition/queue rules application-service-api.md L37-99 and L195-204; `invite_room_state`/`knock_room_state` under `unsigned` added to m.room.member.yaml L144-173 (1.16 made m.room.create required); stripped-state schema core-event-schema/stripped_state.yaml requires type/state_key/content/sender; C-S stripped state prose client-server-api/_index.md L3312-3388; S-S /invite schema invites-v1/v2.yaml require m.room.create and room-version formatting; S-S apply stripping/pruning before passing to clients (L963+). MSC2375 split unstable (TS) from stable (other fields).
