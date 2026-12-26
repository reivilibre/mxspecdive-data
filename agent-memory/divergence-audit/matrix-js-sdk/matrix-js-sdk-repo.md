---
tags:
- matrix_js_sdk
- audit
---
matrix-js-sdk audit workspace: git metadata at /repo.git has a stale core.worktree, so run `GIT_DIR=/repo.git GIT_WORK_TREE=/repo git ...` (plain `git --git-dir=/repo.git` fails with a chdir error). MatrixRTC code lives in src/matrixrtc/ (types.ts = notification parsing/validation, MatrixRTCSession.ts = sending, client.ts = sendRtcDecline), sticky store in src/models/room-sticky-events.ts, event/push-rule ids in src/@types/{event,PushRules}.ts.