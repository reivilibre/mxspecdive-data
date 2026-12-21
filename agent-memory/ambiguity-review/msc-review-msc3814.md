---
tags:
- msd
- spec_dive
- workflow
---
- MSC3814 (dehydrated devices with SSSS) reviewed 2026-12-21: 13 entries in /work/out/ambiguities.toml; no previous.toml present. /spec has no dehydration endpoints (spec v1.19 prose); device ID rules _index.md ~2381 (OAuth-safe alphabet), to-device format send_to_device.md, keys upload keys.yaml + definitions/device_keys.yaml.
- msc.md is hard-wrapped at ~80 cols: quotes spanning lines must carry real newlines; build them by slicing lines and escaping \n in TOML string values.
- Unstable-prefix prose in MSC3814 spells the error `M_UNRECOGNISED`; spec error code is `M_UNRECOGNIZED`.
