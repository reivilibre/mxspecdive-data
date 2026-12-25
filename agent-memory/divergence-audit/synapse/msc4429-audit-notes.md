---
tags:
- audit
- msc4429
- synapse
---
MSC4429/Synapse audit (commit 5c580eb4, Dec 2026): Synapse implements legacy-sync profile updates under the unstable filter field `org.matrix.msc4429.profile_fields` (synapse/api/filtering.py:141,233) and sync response key `org.matrix.msc4429.users` (synapse/rest/client/sync.py:379), both gated on config `server.include_profile_updates_in_sync` (default false). Sync handler: synapse/handlers/sync.py:2706-2993. Stream tokens: `profile_updates_key` StreamToken field (synapse/types/__init__.py:1238), recorded in synapse/storage/databases/main/profile.py:919 and membership changes in events.py:2245. Docs say local users only. No stable identifiers, no `/versions` `org.matrix.msc4429.stable`. `PUT /profile/{userId}/{keyName}` accepts `null` only when the feature flag is on (synapse/rest/client/profile.py:310).