---
tags:
- msc_conversion
---
conversion.toml pitfalls:
- `quote` values copied from prose often span several lines: a double-quoted basic string breaks TOML on the newline. Use a literal multiline string (`quote = '''\n...\n'''`) and strip the outer newlines when checking against the source file.
- `[[block]]` is for existing things only (existing events/endpoints/prose paragraphs); behaviour of a new event goes into its schema `description`, not blocks.
- Validate the TOML with python3 `tomllib.load` and check each quote is an exact substring of its `document` (original line breaks preserved).