---
tags:
- msc_review
- msd
- spec_dive
---
MSC4306 (thread subscriptions) reviewed 2026-12-23: /work/out/ambiguities.toml has 18 entries, all resolved=false (no earlier review existed for this MSC). Spec is v1.20 (/spec content/client-server-api/modules/push.md, threading.md, mentions.md, ignore_users.md; data/api/client-server/pushrules.yaml + definitions/push_condition.yaml + push_rule.yaml). No `postcontent` kind, `thread_subscription` condition, subscription endpoint, or error codes exist in /spec. Highest-scoring gaps: `automatic` request field is an event ID string/object in request examples but described as boolean `false` and returned as boolean; unstable feature advertised via `/_matrix/clients/versions` (spec endpoint is `/_matrix/client/versions`); `thread_subscription` condition defined as false for non-thread events with no statement on fall-through. Push-rules API kind enum only has override/underride/sender/room/content. Quote-field pitfall: exact per-line substring from msc.md, escape `"` as `\"`; validated with tomllib + line containment.