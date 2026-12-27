---
tags:
- matrix_js_sdk
- audit
---
matrix-js-sdk audit workspace: git metadata at /repo.git has a stale core.worktree, so run `GIT_DIR=/repo.git GIT_WORK_TREE=/repo git ...` (plain `git --git-dir=/repo.git` fails with a chdir error). MatrixRTC code lives in src/matrixrtc/ (types.ts = notification parsing/validation, MatrixRTCSession.ts = sending, client.ts = sendRtcDecline), sticky store in src/models/room-sticky-events.ts, event/push-rule ids in src/@types/{event,PushRules}.ts. Location/beacon code: src/@types/{beacon,location}.ts, src/models/beacon.ts, beacon helpers in src/content-helpers.ts, and beacon processing in src/models/room-state.ts + src/sync.ts. `UnstableValue.name` returns the unstable prefix (it overrides the stable-first NamespacedValue.name), so constants declared with UnstableValue send unstable names only.