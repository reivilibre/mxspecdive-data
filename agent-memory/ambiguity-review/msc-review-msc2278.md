---
tags:
- msc_review
- spec_dive
- msc2278
---
- MSC2278 (DELETE /_matrix/media/r0/download/{serverName}/{mediaId} for expired/redacted attachments) reviewed 2026-12-23: /work/out/ambiguities.toml has 9 entries, all resolved=false (no /work/previous.toml). Core gaps: undocumented quarantine state, DELETE endpoint has no schema/JSON body, uses deprecated /_matrix/media/r0 prefix contradicted by spec v1.11+ authenticated /_matrix/client/v1/media/* migration, unencrypted refcounting undefined (fields/redaction timing), encrypted MIME heuristic (application/aes-encrypted / application/octet-stream) optional, client-driven deletes with no server-side permission check. Spec has no m.room.retention (MSC1763 not merged).
- TOML workflow: validate with tomllib binary mode + quote substring of a single msc.md line.