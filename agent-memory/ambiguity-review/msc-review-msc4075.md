---
tags:
- msd
---
MSC4075 (MatrixRTC invites) reviewed 2026-12-22: /work/out/ambiguities.toml has 9 entries (2 medium: lifetime>2min validity/capping, decline activeness not scoped to sender/targeting; 7 low: self-mention never active, negative ts, withdrawal stickiness/redaction, duplicate-target-set identity, encrypted push-rule overlap, missing schemas/invalid handling, unstable prefix msc4310/rtc.notification).
Spec state v1.20: MatrixRTC module content/client-server-api/modules/matrixrtc.md + sticky_events.md; schemas m.rtc.{slot,member,encryption_key}.yaml; no m.rtc.invite/decline schema or push rules in spec yet.