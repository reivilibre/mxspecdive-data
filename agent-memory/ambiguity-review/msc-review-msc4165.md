---
tags:
- msc_review
- spec_dive
---
MSC4165 (remove own power level on deactivation) reviewed 2026-12-23; /work/out/ambiguities.toml has 10 entries, all resolved=false, no previous.toml. High: room auth rules (every room version, v12 rule 10.9/10.10) reject removing a user's own `users` entry when its level >= sender's, so the top-power-level case the MSC targets is never authorised. Medium: no `users` entry case (high users_default, v1-11 creator); removing entry can raise level if users_default >= entry; rooms "currently in" undefined; order relative to deactivation/leaving; no failure handling. Low: v12 creators, content copying (stringy/floaty values v1-9), OAuth account-management deactivation path, other privilege fields (restricted join rules invite).