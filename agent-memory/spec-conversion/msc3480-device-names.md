---
tags:
- matrix_spec
- msc_conversion
- msc3480
---
matrix-spec conversion for MSC3480 (private device names):
- No new endpoints/events/unstable names (MSC's "Unstable prefix" says none needed): conversion.toml has notes + [[block]]s only.
- `device_display_name` lives in: CS keys.yaml POST /keys/query response `unsigned.device_display_name` (operationId queryKeys), SS user_keys.yaml POST /user/keys/query (`queryUserEncryptionKeys`), SS user_devices.yaml GET /user/devices/{userId} (`getUserDevices`), SS definition event-schemas/m.device_list_update.yaml (`content.device_display_name`, removed by MSC).
- CS device list/lookup return shared `data/api/client-server/definitions/client_device.yaml` (`display_name`) via device_management.yaml getDevices/getDevice.
- Pusher's `device_display_name` is an application-defined pusher field, unrelated — leave it.
- Prose: content/server-server-api.md "## Device Management" (device list update + name changes), content/client-server-api/modules/device_management.md "Security considerations" (names publicly visible).
- Block pointers are plain JSON Pointers relative to the resolved operation: escape only `~`→`~0` and `/`→`~1` (e.g. `application~1json`). Do NOT percent-encode `^` in patternProperties keys: write `^@` literally (the validator unescapes `~1`/`~0` only). Verify each pointer resolves, plus quote substrings exist in the document.