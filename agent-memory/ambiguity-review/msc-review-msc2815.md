---
tags:
- msd
- spec_dive
- workflow
---
- MSC2815 reviewed 2026-12-22: 10 entries (prefixes missing HTTP status codes, content-keep-ms semantics, query param types, deleted-vs-not-received, power-level state timing, federation/room-upgrade, redacted_because, server-admin bypass, capability discovery, non-moderator visibility). All resolved=false.
- Key spec facts: `GET /rooms/{roomId}/event/{eventId}` in data/api/client-server/rooms.yaml documents only 200 and 404 (`M_NOT_FOUND`); redact power level defined in power_levels; `rooms/fragments/v3-handling-redactions.md` describes server-side redaction application; `content/client-server-api/_index.md` §Redactions says servers "should include" `unsigned.redacted_because`.