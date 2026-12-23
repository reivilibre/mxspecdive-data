---
tags:
- msc_review
- spec_dive
- msc2787
---
- MSC2787 (Portable Identities: UPK/UDK/attestations) reviewed 2026-12-23: /work/out/ambiguities.toml has 16 entries, all resolved=false (no earlier review; out/ was empty). IDs: upk-format-names-udk, server-signature-removed, attestation-signed-object-and-canonicalisation, udk-server-key-registration, membership-state-key-and-sender-format, attestation-validity-auth-events-order, soft-fail-re-evaluation-undefined, attestation-revocation-and-replacement, redaction-preserves-attestation, redaction-recursion-undefined, attestation-renewal-and-multiple-attestations, upk-ban-undefined, mxid-to-upk-mapping-undefined, user-signalling-undefined, create-event-signing, multiple-servers-same-user-disambiguation.
- Spec v1.20 has no attestation/UPK/UDK text anywhere; context used: server-server-api.md auth events selection + rejection/soft failure (~L530-710; "once accepted an event cannot become soft-failed retrospectively"), rooms/fragments/v1-auth-rules.md (state_key is MXID, sender domain), rooms/fragments/v11-redactions.md (m.room.member preserves membership, join_authorised_via_users_server, third_party_invite.signed).
- Pitfall: whole quote paragraphs compared with `q in '\n'.join(lines)` failed (probably wrapping whitespace); validating each non-empty quote line as a substring of some msc.md line passed.
