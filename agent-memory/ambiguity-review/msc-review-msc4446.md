---
tags:
- msd
- spec_dive
- msc_review
- msc4446
---
- MSC4446 (allow_backward on /read_markers + /receipt) reviewed 2026-12-23: /work/out/ambiguities.toml has 9 entries, all resolved=false (no /work/previous.toml). IDs: backward-receipts-rule-conflict (high, contradiction: /receipt rejects allow_backward=true for non-m.fully_read vs monotonicity rule), order-comparison-undefined (medium), unknown-or-non-room-event-ids (medium), partial-update-semantics (medium), read-markers-flag-applies-to-which-fields (low), matching-value-side-effects (low), missing-marker-fallback (low), unstable-prefix-precedence-and-unknown-field (low), missing-schema-for-allow-backward (low).
- Spec state: /spec v1.20 read_markers.yaml L43 (`m.fully_read` single-line quote), receipts.yaml L41-58 and L101-117 (`400 M_INVALID_PARAM` already only for `thread_id`), read_markers.md L45-56 server MUST push account-data via /sync. No `allow_backward`/`msc4446` anywhere in /spec yet.
- TOML quoting pitfall: build single-line quotes only, avoid raw newlines inside `description` (use triple-quoted or escaped), validate with tomllib.loads + substring check against each msc.md splitline.
