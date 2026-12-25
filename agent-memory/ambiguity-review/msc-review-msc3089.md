---
tags:
- msc_review
- spec_dive
- msc3089
---
MSC3089 (file trees) reviewed 2026-12-25: /work/out/ambiguities.toml has 16 entries, all resolved=false (no earlier review/IDs existed). Main gaps: leaf event type contradiction (`m.file` event vs current `m.room.message` + msgtype `m.file`); m.branch state discovery/permissions (state_default 50) undefined; edit-adds-m.leaf vs m.new_content; tree-space definition/subtype inheritance; ordering vs m.space.child order; no limits. Spec v1.20 has no m.leaf/m.branch/m.data_tree; room types list in _index.md only m.space/m.policy.
Quote-field pitfall: exact per-line substring of msc.md (wrapped lines split quotes); `edit_lines` not needed — build with json.dumps, validate via tomllib.loads(text) and quote-substring check.
