---
tags:
- msc_review
- msc3917
- spec_dive
- msd
---
- MSC3917 (cryptographically constrained room membership) reviewed 2026-12-23: /work/out/ambiguities.toml has 21 entries, all resolved=false. IDs: no-room-version-defined, room-id-format-conflict, room-id-versus-rrk-prefer, signature-scope-content-vs-event, creator-key-missing-from-verification, parent-event-ambiguity, join-rules-allow-unsigned, unstable-prefix-structure, unstable-endpoint-redefinition, tombstone-and-power-signed-state, unsigned-membership-events-format-and-trust, unspecified-errors, identity-server-signed-data, threepid-invite-branch-contradiction, third-party-invite-undesignated-fields, incomplete-event-content-schemas, share-material-option, no-remediation-for-invalid-membership, star-child-key-and-retroactivity, uri-parameter-rrk, legacy-client-participation.
- Spec state: /spec v1.20 has no RRK/room_signing references; v12 (opaque server-chosen room IDs, room_id omitted from create) already exists, conflicting with MSC3917's "RRK is the room ID". Third-party invite flow in content/client-server-api/modules/third_party_invites.md (homeserver emits m.room.third_party_invite after /store-invite).