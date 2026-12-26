---
tags:
- msc4259
- synapse
- audit
---
MSC4259/Synapse audit (commit 5c580eb4, Dec 2026): no support at all. `EduTypes` (synapse/api/constants.py:205) has no `m.profile`/`uk.tcpip.msc4259.profile`; profile setters in synapse/handlers/profile.py (set_displayname:338, set_avatar_url:461, set_profile_field:790, delete_profile_field:877) send no EDU; `FederationHandlerRegistry.on_edu` (synapse/federation/federation_server.py:1716) drops unknown EDU types with only a warning at :1742. Only the federation `profile` query handler is registered (profile.py:92). `get_locally_known_profiles` (profile.py:138) and the MSC4536 profile query endpoint (rest/client/profile.py:474) note remote profiles are not stored, pending MSC4259. Remote profiles are fetched on demand via `federation.make_query("profile")` only. Profile update stream/sliding sync (MSC4429) is local-users only.