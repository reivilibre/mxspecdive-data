---
tags:
- msc4293
- synapse
- audit
---
MSC4293/Synapse audit (commit 5c580eb4, Dec 2026): redact-on-kick/ban only under experimental `msc4293_enabled` (synapse/config/experimental.py:413) and only the unstable field `org.matrix.msc4293.redact_events`. Logic: storage/databases/main/events.py:463-600 (records `room_ban_redactions`; `_can_sender_redact` at :544; `redact_end_ordering` updated when a later leave/join ends the ban — unban or rejoin), read-side events_worker.py:1745-1773 (appends membership event ID to `unconfirmed_redactions`), serialiser rust/src/events/serialize.rs:277 for `unsigned.redacted_because`, request proxy synapse/rest/client/room.py:1396. Tests tests/rest/client/test_rooms.py:5190.