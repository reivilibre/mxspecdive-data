---
tags:
- audit
- synapse
- msc4108
---
MSC4108/Synapse audit (commit ceb7e5b2, Dec 2026): Synapse only has the superseded 2024 rendezvous API at unstable org.matrix.msc4108/rendezvous (synapse/rest/client/rendezvous.py, experimental msc4108_enabled, requires MAS) plus experimental MSC4388 rendezvous (/io.element.msc4388/rendezvous, msc4388_mode default off). No device_authorization / oauth2/device/token endpoints, no m.login.* message handling. auth_metadata is a MAS passthrough (synapse/rest/client/auth_metadata.py). /versions advertises org.matrix.msc4108 (rust/src/handlers/versions.rs:334).

Repo layout gotcha: /repo/.git is a broken submodule pointer; use GIT_DIR=/repo.git GIT_WORK_TREE=/repo (e.g. `GIT_DIR=/repo.git GIT_WORK_TREE=/repo git --no-pager log`), never `cd /repo && git`. Read-only source, output only under /work/out/.
