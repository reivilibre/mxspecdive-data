---
tags:
- matrix_spec_dive
- git
- element_web
---
`/repo.git/config` records a `worktree` path that does not exist in this sandbox, so plain `git -C /repo log` fails with "cannot chdir". Run history commands as `GIT_WORK_TREE=/repo git --git-dir=/repo.git -c safe.directory='*' log ...` from `/repo`. Element Web has no `node_modules`; `matrix-widget-api` and `matrix-js-sdk` sources are not available locally, so widget behaviour is inferred from usage in `apps/web/src/stores/widgets/`.