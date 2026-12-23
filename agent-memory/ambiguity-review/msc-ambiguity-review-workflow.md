---
tags:
- workflow
- msc_review
- search
---
Write ambiguities.toml entry-by-entry with all 7 fields (id,title,category,severity,description,quote,resolved). Quote must be an exact substring of a single line of msc.md (whitespace/indentation matters; wrapped lines break). Validate with python3: tomllib.loads(open(p).read()) (open in text mode) and `any(quote in line for line in msc.md split lines)`. Renaming IDs is fine when no earlier review exists for the MSC (out/ was empty here).