---
tags:
- spec_dive
- msc_review
- msc4095
---
- MSC4095 (Bundled URL previews) reviewed 2027-01-01: /work/out/ambiguities.toml has 10 entries, all resolved=false (no prior notes).
- Spec v1.20 facts used: no `m.url_previews` anywhere; `/media/preview_url` is `GET /_matrix/client/v1/media/preview_url` (authed-content-repo.yaml ~L337), v3 endpoint deprecated; 200 response schema only defines `matrix:image:size` (int64) and `og:image` (uri) plus additionalProperties for OpenGraph. `m.preview_url` capability added v1.20 (403 M_FORBIDDEN when disabled); `m.media_preview_config` module (v1.20) covers "Thumbnails returned by URL previews". Extensible Events / MSC1767 not in spec; `m_text_content_block.yaml` exists only as a component for m.topic. Redaction v11+ strips all content of m.room.message.
