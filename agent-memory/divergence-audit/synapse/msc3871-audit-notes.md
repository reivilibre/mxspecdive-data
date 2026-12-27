---
tags:
- audit
- synapse
- msc3871
---
MSC3871/Synapse audit (commit 5c580eb4, Dec 2026): no support — `/messages` has no `gaps`/`org.matrix.msc3871.gaps` field (synapse/rest/client/room.py encode_messages_response ~line 939, GetMessagesResult in synapse/handlers/pagination.py:78), no `org.matrix.msc3871(.stable)` in rust/src/handlers/versions.rs UnstableFeatureMap, gaps only detected for depth-based foreground backfill (pagination.py:587-640). Pitfall: `/repo.git` has an unmerged remote branch `madlittlemods/msc3871-gappy-timeline` with a prototype; `git log --all --grep` finds it but it is not an ancestor of HEAD (check `merge-base --is-ancestor`). Not to be confused with the internal `timeline_gaps` table for `/sync` `limited` (synapse/handlers/sync.py:1056).
