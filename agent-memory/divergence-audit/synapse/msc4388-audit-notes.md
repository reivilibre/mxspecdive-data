---
tags:
- msc4388
- synapse
- audit
---
MSC4388/Synapse audit (HEAD e223e522, Jan 2027): rendezvous API fully implemented but only unstable /_matrix/client/unstable/io.element.msc4388/rendezvous, gated on experimental_features.msc4388_mode (default off; open/authenticated require MAS). Files: synapse/rest/client/rendezvous.py (servlets MSC4388*Servlet), rust/src/msc4388_rendezvous/{mod.rs,session.rs} (handler, session; error IO_ELEMENT_MSC4388_CONCURRENT_WRITE), config synapse/config/experimental.py:295-365, synapse/server.py:1223, OpaqueIdentifier rust/src/identifier.rs:264 (txnId 255-byte check), optional auth helper get_optional_user_by_req in synapse/api/auth/base.py:287. Tests tests/rest/client/test_msc4388_rendezvous.py. Pitfall: /repo.git has unmerged origin branches stabilising it (6f0e65a8c0 "Stabilise MSC4388", b069951af5 "Allow the rendezvous API to be enabled without MAS"); check merge-base --is-ancestor before citing. Separate legacy MSC4108 API at org.matrix.msc4108/rendezvous is unrelated. QR code format and HPKE secure channel are client-side, not in Synapse.