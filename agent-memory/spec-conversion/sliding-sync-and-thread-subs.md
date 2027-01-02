---
tags:
- msc_conversion
- matrix_spec
---
MSC4186 (sliding sync) and MSC4306 (thread subscriptions) are in /work/spec (base commit):
- Sliding sync is `POST /v4/sync`, operationId `syncV4`, in data/api/client-server/sync.yaml (also `GET /v3/sync` in same file); shared request/result definitions in data/api/client-server/definitions/sync_*.yaml, room_subscription.yaml, required_state_request.yaml. The `extensions` maps are plain `additionalProperties: {type: object}`; per-extension properties are added as `properties.<name>` alongside (e.g. `typing`).
- A sliding sync extension is defined as `definitions/sliding_sync_<name>_extension_config.yaml` (allOf the common `sliding_sync_extension_config.yaml`, or `sliding_sync_room_extension_config.yaml` for per-room extensions) and `sliding_sync_<name>_extension_result.yaml`, with metadata-only configs adding just a description. The typing extension is the worked example (inlined schema, no `$ref` to event schemas there).
- Do not `$ref` a fragment of an event schema (`.../m.receipt.yaml#/properties/content`): event schemas under data/event-schemas/schema are JSON Schema with allOf inheritance and are not reusable fragments. Inline the payload structure in the definition instead.
- MSC4306's endpoints live in data/api/client-server/thread_subscriptions.yaml (PUT/DELETE/GET on `/rooms/{roomId}/thread/{eventId}/subscription`, operationIds put/delete/getThreadSubscription). Check before writing a file of the same name: a new endpoint for a related MSC must be appended to this file, not overwrite it.
- Neither thread_subscriptions.yaml nor sync.yaml is referenced by a `content/` shortcode page for thread_subscriptions (threading.md only includes threads_list).