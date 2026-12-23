---
tags:
- msc_review
- msc2108
- spec_dive
---
- MSC2108 (sync over SSE, `/sync/sse`) reviewed 2026-12-23: /work/out/ambiguities.toml has 14 entries, all resolved=false (no previous.toml). High: no SSE wire format (media type/JSON framing/event names); `/sync` semantics don't say how batches may be split into stream events (limited timelines, initial sync); `Last-Event-ID` header is not what a browser EventSource sends (it sends `Last-Event-ID` from the SSE `id:` field); repeated state/events across successive syncs. Medium: `next_batch` as SSE `id` collides with event IDs; `full_state=true` on a stream; first-connection/reconnect token rules; `heartbeat_interval` type/range/errors (seconds vs /sync's ms); no error responses/status codes for /sync/sse; reconnect backoff and stream lifetime; existing `/sync` prose (long-poll wording, guest endpoints) not extended. Low: heartbeat comment payload bytes; transport/auth (EventSource can't set Authorization); endpoint prefix/version discovery.
- Spec state v1.20: no SSE anywhere; sync.yaml has only 200 response, no error responses; `/sync` prose in content/client-server-api/_index.md L3438-3560 (long-poll wording L3461-3468); rate limiting _index.md L282-300 (M_LIMIT_EXCEEDED + Retry-After); guest endpoints list modules/guest_access.md L35-45 includes /sync.
