---
tags:
- msc_review
- spec_dive
---
MSC4566 (MatrixRTC PSTN signalling / invite_progress) reviewed 2026-12-22: 7 entries in /work/out/ambiguities.toml, all resolved=false, all new IDs (no previous.toml). High: progress-entry lookup keys by member.id but progress events are keyed by invite_id|member_id in the ephemeral map. Medium: sticky duration SHOULD shorter than lifetime; early-member leave rule reads "has a ringing entry" (inverted vs. current state answer); no JSON schema for m.rtc.invite_progress; "targeted by the referenced invite" left to MSC4075. Low: unstable names missing for some keys/states; no rule for out-of-order/duplicate progress.
Spec state v1.20: /spec has MatrixRTC (content/client-server-api/modules/matrixrtc.md: m.rtc.slot/member/encryption_key, m.rtc.member sticky_key == member.id, join rules) and sticky events (modules/sticky_events.md: tie-break on origin_server_ts + sticky.duration_ms, ephemeral map key (room_id, sender, type, sticky_key), invalidation by sticky event with same key). No MSC4075/4354 invite/decline events in spec yet; event-schemas has m.rtc.member/slot/encryption_key only.
