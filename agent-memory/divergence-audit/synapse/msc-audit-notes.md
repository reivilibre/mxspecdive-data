---
tags:
- audit
- synapse
- msc4108
- msc4195
---
MSC4108/Synapse audit (commit ceb7e5b2, Dec 2026): Synapse only has the superseded 2024 rendezvous API at unstable org.matrix.msc4108/rendezvous (synapse/rest/client/rendezvous.py, experimental msc4108_enabled, requires MAS) plus experimental MSC4388 rendezvous (/io.element.msc4388/rendezvous, msc4388_mode default off). No device_authorization / oauth2/device/token endpoints, no m.login.* message handling. auth_metadata is a MAS passthrough (synapse/rest/client/auth_metadata.py). /versions advertises org.matrix.msc4108 (rust/src/handlers/versions.rs:334).

MatrixRTC layout (commit e223e522, Jan 2027): client endpoints in synapse/rest/client/matrixrtc.py (register_servlets at bottom), logic in synapse/handlers/matrixrtc_livekit.py, config in synapse/config/matrixrtc.py (matrix_rtc.transports, advertise_msc4195_stable), federation servlet in synapse/federation/transport/server/federation.py, unstable features in rust/src/handlers/versions.rs, `org.matrix.msc4195.stable` guard in rust/src/config/mod.rs. LiveKit endpoints can be proxied to an appservice via MSC4512 (`rtc/livekit` proxy prefix, synapse/appservice/__init__.py) — default impl is only a relay, Synapse never runs an SFU. Tests: tests/rest/client/test_matrixrtc_livekit.py.

Repo layout gotcha: /repo/.git is a broken submodule pointer; use GIT_DIR=/repo.git GIT_WORK_TREE=/repo (e.g. `GIT_DIR=/repo.git GIT_WORK_TREE=/repo git --no-pager log`), never `cd /repo && git`. Read-only source, output only under /work/out/.
