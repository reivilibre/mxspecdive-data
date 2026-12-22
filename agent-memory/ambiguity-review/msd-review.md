---
tags:
- msd_review
---
- Spec checkout at /spec (content/, data/api/, data/event-schemas/), not /work/spec. Output /work/out/ambiguities.toml; every entry ends with `resolved = false`; quotes must be exact substrings of /work/msc.md (wrapped ~80 cols: keep the \n and the leading indentation of continuation lines, e.g. `to\n  the other client`). Validate with python3 tomllib + substring check.
- Key verification lives in content/client-server-api/modules/end_to_end_encryption.md (framework ~line 492, SAS error list ~L800, QR ~L1190) and event schemas data/event-schemas/schema/m.key.verification.*.yaml; cancel schema requires code + reason, transaction_id "required when sent as a to-device message". Secrets/4S is content/client-server-api/modules/secrets.md (sharing via m.secret.request/m.secret.send, L309+).