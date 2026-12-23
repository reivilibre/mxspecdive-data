---
tags:
- msd
- spec_dive
- msc_review
---
- MSC4460 (Extensible Events alternative unstable support) reviewed 2026-12-23: /work/out/ambiguities.toml has 9 entries, all resolved=false, all new IDs (no /work/previous.toml). IDs: hybrid-event-client-only-validation (high), m-room-topic-exempt-from-stable-room-version-gate (high), unstable-prefix-not-specified (high), no-schema-for-hybrid-room-message-content (medium), stable-content-block-room-version-undefined (medium), poll-content-blocks-undefined (medium), replacement-content-blocks-unaddressed (medium), contradiction-other-block-wording (medium), sticker-content-blocks-vs-stable-gate (low).
- Spec state v1.20: MSC1767/3381/3551/3552/3553/3927/3955 not in /spec; only stable content block present is `m.topic`/`m.text` in /spec/data/event-schemas/schema/m.room.topic.yaml (component m_text_content_block.yaml); polls absent; default room version 12; no extensible-events room version; /spec/content/proposals.md L411-530 unstable-prefix process.
- Quotes validated: each is an exact substring of one line of /work/msc.md, description single-line escaped; parsed with tomllib.
