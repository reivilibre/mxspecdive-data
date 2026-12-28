---
tags:
- msc_conversion
- conventions
---
conversion.toml block `text` is a TOML basic multiline string (`"""`): backslashes such as `\s` or `\x20` in markdown/regex need doubling (`\\s`, `\\x20`) or tomllib fails with "Unescaped '\' in a string". TOML literal strings (`'''`) avoid escaping but cannot contain `'''`. Also avoid two [[block]]s with the same quote anchor; fold related prose into one block or pick a distinct paragraph/row anchor.