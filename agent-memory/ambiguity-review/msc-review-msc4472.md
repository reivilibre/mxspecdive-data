---
tags:
- msc_review
- spec_dive
- msc4472
---
MSC4472 (deprecated room-version stability kind) reviewed 2026-12-23: 7 entries in /work/out/ambiguities.toml, all resolved=false, new IDs. High: RoomVersionStability enum in data/api/client-server/capabilities.yaml only allows stable/unstable (lines 72-75), MSC doesn't say schema changes. Medium: legacy-client treatment of unknown stability value; how servers present unstable value to old clients; whether deprecated may be labelled unstable; contradiction when default is deprecated; whether createRoom may reject deprecated version (deferred to MSC4453). Low: unstable value uses uk.timedout.mcs... lowercase vs vendor-prefix convention, no unstable feature flag. Note: /work/out is empty at start for this MSC; memory msc-ambiguity-review-workflow has tomllib validation recipe.