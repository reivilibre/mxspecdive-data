---
tags:
- workflow
- msc_review
- search
---
Write ambiguities.toml entry-by-entry with all 7 fields (id,title,category,severity,description,quote,resolved). Quote must be an exact substring of a single line of msc.md (whitespace/indentation matters; wrapped lines break). Validate with python3: `tomllib.load(open(p,'rb'))` — this Python's tomllib requires binary mode (text mode raises TypeError) — and `any(quote in line for line in open('/work/msc.md').read().splitlines())`. Renaming IDs is fine when no earlier review exists for the MSC (out/ was empty here).