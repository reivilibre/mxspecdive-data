---
tags:
- matrix_js_sdk
- audit
---
matrix-js-sdk audit workspace: git metadata at /repo.git has a stale core.worktree; use `GIT_DIR=/repo.git GIT_WORK_TREE=/repo git ...` (plain `git --git-dir` chdir-errors). `git log -N` is unsupported by this git build; use `git log -n N`. Legacy 1:1 call code in src/webrtc/call.ts (MatrixCall, CallEvent, sendVoipEvent + CallEventType union at ~294, TimelineEvents in src/@types/event.ts ~367, event->call routing in src/webrtc/callEventHandler.ts switch ~400, event content interfaces in src/webrtc/callEventTypes.ts), tests spec/unit/webrtc/call.spec.ts. MatrixRTC code in src/matrixrtc/. `UnstableValue.name` returns the unstable prefix (overrides stable-first NamespacedValue.name), so constants declared with UnstableValue send unstable names only.