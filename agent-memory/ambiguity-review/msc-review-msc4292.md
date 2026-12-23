---
tags:
- msc_review
- spec_dive
- msd
---
MSC4292 (client handling of incompatible room versions: `supported_room_version` query param on `/sync` + response `incompatible_rooms`) reviewed 2026-12-23: /work/out/ambiguities.toml has 10 entries, all resolved=false, all new IDs (no prior review). IDs: incompatible-rooms-moved-without-schema (medium), compatibility-relation-undefined (high), spec-prohibits-ordering-room-versions (medium, contradiction with rooms/_index.md "no implicit ordering or hierarchy"), known-version-list-not-bound-to-spec (medium, v12 exists), unknown-version-ignored-to-empty-set (medium), default-set-excludes-versions-with-client-changes (medium, default {1,3,4} vs v11/v12), no-limit-on-supported-room-version-parameters (low), unstable-prefix-opt-in-semantics (low), incompatible-room-contents-still-delivered (low), no-guidance-on-other-sync-options (low).
Spec state v1.20: /spec has no MSC4292 text; sync.yaml already has `use_state_after` precedent (servers MAY implement ahead, infer from response field) and `rooms.join/invite/knock/leave`; sync.yaml has no error responses at all; `/spec/content/rooms/_index.md` feature matrix + "no implicit ordering", room version grammar (max 32 chars, a-z0-9.-); v11/v12 have "Client considerations" sections.
Pitfall: [[ambiguity]] blocks need `resolved = false` explicitly after `quote`; omitted it first and validation caught it (required key set {id,title,category,severity,description,quote,resolved}). Quotes single-line substrings of hard-wrapped msc.md; validate with tomllib + any(quote in line).