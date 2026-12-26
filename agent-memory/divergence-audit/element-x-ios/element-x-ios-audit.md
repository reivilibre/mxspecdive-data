---
tags:
- element_x_ios
- audit
- matrix_rtc
---
Element X iOS audit notes:
- /repo.git has core.worktree pointing at a missing path; use `GIT_DIR=/repo.git GIT_WORK_TREE=/repo git ...` for history.
- MatrixRustSDK is a remote SwiftPM package (project.yml, exactVersion 26.12.22); its source is not vendored, so event-level Matrix feature logic (e.g. MSC4075 rtc notification handling) is not inspectable in this repo. App-side handling is only the typed SDK `EventContent`/`RoomInfo` wrappers (NSE/Sources/NotificationHandler.swift, ElementX/Sources/Services/ElementCall/*, JoinedRoomProxy.swift).
- RTC push-rule toggles come through NotificationSettingsProxy (isInviteForMeEnabled/isCallEnabled); no push rule IDs appear in the repo.
- Notification rendering lives in NSE/Sources (NotificationHandler.swift preprocessNotification, NotificationContentBuilder.swift); earlier audits needed exact quotes from /work/msc.md, which sometimes wraps lines mid-sentence — check exact text before quoting in TOML.
