---
tags:
- msc_review
- spec_dive
---
MSC4511 (sparse topology query API, `/_matrix/federation/unstable/tk.nutra.msc4511/topology_query`) reviewed 2026-12-23: /work/out/ambiguities.toml has 30 entries, all resolved=false (no previous.toml existed), 15 medium / 15 low. Main themes: event_fields omission vs positional alignment (contradiction), no response schema/value typings for dense fields (`prev_events` list vs object, `rejected` bool vs string), compute alignment (`computed` per compute name vs flat), compute pair unknown/wrong-room semantics, wrong-room label depends on undefined cross-room policy, historical visibility is lowercase 'should', `limited` one flag for all causes, defaults only SHOULD, no rate-limit error, no max lengths.
Spec state: federation endpoints in /spec/content/server-server-api.md + /spec/data/api/server-server/*.yaml (openapi 3.1); content has `{{% http-api ... %}}` macros and macro-based boxes. Room v11+ moves redacts into content; v12 room IDs hash of create event. `origin` top-level field removed from events in v11 redaction rules.
Quote pitfall: hard-wrapped lines -> quote must be exact substring of one line; validate tomllib + any(q in line).