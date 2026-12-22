---
tags:
- msd
- spec_dive
- workflow
---
- MSC4575 (MatrixRTC `m.full_mesh` transport, P2P WebRTC) reviewed 2026-12-22: 14 entries in /work/out/ambiguities.toml, no /work/previous.toml existed (all new IDs). Spec state v1.20 has MatrixRTC core (MSC4143): `/spec/data/api/client-server/rtc.yaml`, `voip.yaml` (turnServer: username/password/uris/ttl all required), `/spec/content/client-server-api/modules/matrixrtc.md`, `/spec/data/event-schemas/schema/m.rtc.member.yaml` (transports.published is generic object with `type` required, `can_subscribe` array of strings); no MSC4575 or MSC4195 (livekit) text in /spec.
- Quotes validated with whitespace-collapsed substring against msc.md, keys exactly {id,title,category,severity,description,quote,resolved}; none of the quote strings contain literal newlines.