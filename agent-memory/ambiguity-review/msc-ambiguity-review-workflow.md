---
tags:
- workflow
- msc_review
- search
---
MSC ambiguity review: output /work/out/ambiguities.toml, one [[ambiguity]] per gap (id,title,category,severity,description,quote,resolved). Validate with python3 tomllib and check each quote is an exact substring of a singleton line of /work/msc.md (single-line quotes only; multiline TOML quotes are fragile). Categories: missing-limit, undefined-behaviour, missing-error, contradiction, unclear-wording, missing-schema, other. Spec is at /spec (read-only). Notes in memory are hints only.