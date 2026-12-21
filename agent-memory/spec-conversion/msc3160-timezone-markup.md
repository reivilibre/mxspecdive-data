---
tags:
- msc_conversion
- msc3160
---
MSC3160 (HTML `<time datetime>` timezone markup):
- Prose-only change: no schema/API changes, no data/ diff (content/ must stay untouched; validator rejects edits outside data/).
- conversion.toml holds [[block]]s only (quote + replacement text) on content/client-server-api/modules/instant_messaging.md: (1) permitted HTML tag list (quote the wrapped lines ending `caption`, `pre`, `span`, `img`, `details`, `summary`.); (2) permitted-attributes table, quote the `div` row (keep exact trailing spaces before closing |); (3) quote "allowing only a subset of LaTeX and enforcing recursion limits." to insert a new "##### Time markers" subsection after Mathematical messages.
- Unstable prefix: none.
