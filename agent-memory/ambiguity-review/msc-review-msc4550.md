---
tags:
- msd
- spec_dive
- msc_review
---
- MSC4550 (explicit links HTML attribute `data-mx-link`, unstable `data-org.matrix.msc4550.link`) reviewed 2026-12-22: /work/out/ambiguities.toml has 4 entries, all resolved=false (no /work/previous.toml existed). IDs: precedence-with-other-link-presentation (medium, undefined-behaviour: attribute vs mentions module's 'display mentions differently' and other special link styling), attribute-scope-and-multiple-values (low, missing-schema: attr on other tags duplicate/case, sanitiser dropping), relationship-to-plain-url-autolinking (low, unclear-wording), unstable-prefix-vs-stable-attribute (low, unclear-wording: SHOULD + coexistence of both names).
- Spec state: /spec v1.20 instant_messaging.md L66-85 (permitted attributes table, `a` currently target/href only; entire unknown attrs stripped), mentions.md L81-91 ('Clients should display mentions differently'), image_packs.md L120-126 (`data-mx-emoticon` MUST-if-and-only-if precedent). No schema file for HTML attributes (only prose table).
- TOML quoting pitfall: multi-line quotes must keep exact newline + indentation from /work/msc.md (hard-wrapped); use triple-quoted strings. Validate with tomllib.loads + substring check.