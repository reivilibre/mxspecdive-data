---
tags:
- msc4108
- synapse
- audit
---
MSC4108/Synapse audit (commit ceb7e5b2, Dec 2026): Synapse only has the superseded 2024 rendezvous API at unstable org.matrix.msc4108/rendezvous (synapse/rest/client/rendezvous.py, experimental msc4108_enabled, requires MAS) plus experimental MSC4388 rendezvous (/io.element.msc4388/rendezvous, msc4388_mode default off). No device_authorization / oauth2/device/token endpoints, no m.login.* message handling. auth_metadata is a MAS passthrough (synapse/rest/client/auth_metadata.py). /versions advertises org.matrix.msc4108 (rust/src/handlers/versions.rs:334).