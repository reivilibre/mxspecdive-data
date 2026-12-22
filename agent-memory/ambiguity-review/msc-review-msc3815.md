---
tags:
- msd_review
- spec_dive
- msc3815
---
- MSC3815 (3D Worlds) reviewed 2026-12-22: /work/out/ambiguities.toml has 28 entries, all resolved=false. No /work/previous.toml, so no earlier IDs to preserve. Core gaps: no `state_key` for m.world/m.world.avatars; m.world.member has no state_key=sender or power-level rule; m.world.profile prose `avatar_url` vs example `default_avatar_url`; no sandbox/trust rules for `script_url` and no limits on scene sizes; base_scene/asset/info/attribution deferred to MSC3948/4032; /spec has no m.world support.
- /work/msc.md is hard-wrapped: quotes spanning lines must include \n; validate with tomllib and substring check.
