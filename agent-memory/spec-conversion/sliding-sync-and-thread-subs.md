---
tags:
- msc_conversion
- matrix_spec
---
MSC4186 (sliding sync) and MSC4306 (thread subscriptions) are in /work/spec (base commit):
- Sliding sync is `POST /v4/sync`, operationId `syncV4`, in data/api/client-server/sync.yaml (also `GET /v3/sync` in same file); shared request/result definitions in data/api/client-server/definitions/sync_*.yaml, room_subscription.yaml, required_state_request.yaml. The `extensions` maps are plain `additionalProperties: {type: object}`; per-extension properties are added as `properties.<name>` alongside.
- MSC4306's endpoints live in data/api/client-server/thread_subscriptions.yaml (PUT/DELETE/GET on `/rooms/{roomId}/thread/{eventId}/subscription`, operationIds put/delete/getThreadSubscription). Check before writing a file of the same name: a new endpoint for a related MSC must be appended to this file, not overwrite it.
- Neither thread_subscriptions.yaml nor sync.yaml is referenced by a `content/` shortcode page for thread_subscriptions (threading.md only includes threads_list).
