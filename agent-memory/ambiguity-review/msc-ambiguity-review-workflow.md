# Notes on reviewing an MSC for ambiguities (spec-dive)
- Output: /work/out/ambiguities.toml, TOML with [[ambiguity]] tables, fields id,title,category,severity,description,quote,resolved.
- Quote must be an exact substring of a single line of /work/msc.md (wrapped lines break it). Validate with python3: tomllib.load(open(p,'rb')) (binary mode) and any(quote in line for line in open('/work/msc.md').read().splitlines()).
- categories: missing-limit, undefined-behaviour, missing-error, contradiction, unclear-wording, missing-schema, other. severities low/medium/high.
- Keep IDs of earlier reviews for same gaps; rename when none exist. No memory notes were present for MSC3531 before this review.
