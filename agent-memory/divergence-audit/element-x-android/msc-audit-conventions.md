---
tags:
- matrix_spec_dive
- audit
---
For MSC-dive audit runs (Matrix spec dive):
- /repo is read-only; use `git --git-dir=/repo.git --work-tree=/repo` for history.
- Output format: /work/out/support.toml with [[evidence]] and [[divergence]] (code sub-tables). <check the prompt's format snippet; no extra top-level fields beyond status/unstable_only/summary/evidence/divergence>.
- Previous audit lives at /work/previous/support.toml and /work/previous/divergence/*.toml; keep old divergence IDs, mark fixed=true when gone.
- Element X Android QR-login (MSC4108) lives under features/linknewdevice (existing device), features/login/.../qrcode (new device), libraries/matrix/.../linknewdevice and .../auth/qrlogin; the actual protocol is in the Rust SDK (uniffi). Feature flag: FeatureFlags.QrCodeLogin (default false).
