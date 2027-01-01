---
tags:
- element_x_ios
- audit
- matrix_rtc
---
Element X iOS audit notes:
- /repo.git has core.worktree pointing at a missing path; use `GIT_DIR=/repo.git GIT_WORK_TREE=/repo git ...` for history.
- MatrixRustSDK (project.yml, exactVersion 26.12.22) and ElementCall / element-call-ios (exactVersion 0.3.1) are remote SwiftPM packages, not vendored; their source is not inspectable in this repo, so only app-side wrappers and the generated SDK mocks (Components/SDKMocks/Sources/Generated/SDKGeneratedMocks.swift) show which SDK APIs exist.
- MatrixRTC / LiveKit (MSC4143/4195) app-side code lives in ElementX/Sources/Services/NativeCall/ (Matrix/SDKMatrixBackend.swift, Matrix/SDKMappings.swift), gated by AppSettings.nativeCallEnabled (Labs, default false). It delegates all Matrix HTTP to the SDK (rtcLivekitGetToken, rtcLivekitDelegateDelayedLeave, discoverRtcTransports).
- RTC push-rule toggles come through NotificationSettingsProxy (isInviteForMeEnabled/isCallEnabled); no push rule IDs appear in the repo.
- Notification rendering lives in NSE/Sources (NotificationHandler.swift preprocessNotification, NotificationContentBuilder.swift); earlier audits needed exact quotes from /work/msc.md, which sometimes wraps lines mid-sentence — check exact text before quoting in TOML.
