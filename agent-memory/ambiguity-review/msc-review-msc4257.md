---
tags:
- msc_review
- spec_dive
- msd
- msc4257
---
MSC4257 ("Profiles Aren't Auth: move profile contents to separate event") reviewed 2026-12-23: 10 gaps in /work/out/ambiguities.toml, all resolved=false, all new IDs. IDs: no-room-version-or-auth-rules (high), empty-profile-event-authorisation (high), legacy-member-content-precedence (high), redaction-behaviour-undefined (medium), profile-propagation-behaviour (medium), profile-event-content-schema (medium), initial-profile-on-join (medium), is-direct-placement (medium), profile-event-room-version-boundary (medium), unstable-prefix-serialisation (low). Spec v1.20: m.room.member schema has displayname/avatar_url/is_direct/join_authorised_via_users_server/reason/third_party_invite + required membership; redaction (v11) keeps only membership, join_authorised_via_users_server, third_party_invite.signed; auth rule 8 in rooms/v11.md requires @-state_key == sender (only m.room.member exempted by its rules); rigid profile fields + 64 KiB profile size in profile.yaml / m.profile_fields capability; DM module relies on is_direct on invite member event; instant_messaging.md reads displayname from m.room.member for disambiguation and history. Pitfall confirmed again: every [[ambiguity]] needs `resolved = false` explicitly; validate with tomllib + single-line quote containment.