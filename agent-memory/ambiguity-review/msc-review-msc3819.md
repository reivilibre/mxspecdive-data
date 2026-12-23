---
tags:
- msc3819
- msc_review
- spec_dive
- msd_review
---
MSC3819 (widget to-device messages) reviewed 2026-12-23: 10 new entries in /work/out/ambiguities.toml, all resolved=false (no previous review). High: outer-vs-decrypted event type for capability matching; fromWidget `data` shape contradicts /sendToDevice body (`messages` wrapper); MUST-encrypt scope/failure handling unclear. Medium: self/`*` delivery, txnId derivation/retries, unstable `org.matrix.msc3819.` capability string, widget error response shape/mapping, pre-session message delivery, account-level scope for room widgets. Low: `$matrix_device_id` substitution. Note: /spec v1.20 has no widget API module at all (MSC2762/2790/2931 unmerged), so only to_device.yaml and send_to_device.md are context. Quote must be an exact full line or long phrase; single-word quotes like "message"/"encrypt" rejected.