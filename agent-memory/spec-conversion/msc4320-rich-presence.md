---
tags:
- matrix_spec
- msc_conversion
---
MSC4320 conversion:
- MSC4320 only describes `m.rpc` as a custom profile field; it sketches dedicated `/_matrix/client/v3/profile/{userId}/m.rpc` paths and a `localhost:{TBD}/rpc` websocket but gives no unstable paths or message format. `m.rpc` is expressed as a property on `getUserProfile`'s response (profile.yaml) and federation `/query/profile` (server-server/query.yaml), plus `field` enum docs.
- Check-openapi-sources.py rejects anchors like `#rich-presence` — needs `/client-server-api/#rich-presence`.
- Event/profile fields that are just JSON values inside a response (not events/endpoints) get no aliases or [[unstable]]; record the unstable prefix in notes only.
