---
tags:
- matrix_js_sdk
- audit
---
matrix-js-sdk audit workspace: git metadata at /repo.git has a stale core.worktree; use `GIT_DIR=/repo.git GIT_WORK_TREE=/repo git ...` (plain `git --git-dir` chdir-errors). `git log -N` is unsupported by this git build; use `git log -n N`. Legacy 1:1 call code in src/webrtc/call.ts (MatrixCall, CallEvent, sendVoipEvent + CallEventType union at ~294, TimelineEvents in src/@types/event.ts ~367, event->call routing in src/webrtc/callEventHandler.ts switch ~400, event content interfaces in src/webrtc/callEventTypes.ts), tests spec/unit/webrtc/call.spec.ts. MatrixRTC code in src/matrixrtc/. `UnstableValue.name` returns the unstable prefix (overrides stable-first NamespacedValue.name), so constants declared with UnstableValue send unstable names only. MSC4108/4388 code lives in src/rendezvous/ plus src/oauth/authorize.ts; the repo has unmerged remote branches (e.g. origin/hughns/msc4388-stable) with newer implementations — `git log --all` and `git show` can see them, but only the checked-out /repo worktree counts as implemented.
