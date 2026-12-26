---
tags:
- matrix_rust_sdk
- sandbox
- ruma
---
For Matrix Rust SDK audits: Ruma crates (ruma-client-api, ruma-common) are external deps; their sources are NOT on disk in the sandbox and there is no cargo/rustc/network. Infer Ruma request/response types, wire field names and serde renames from SDK usages, mocks (crates/matrix-sdk/src/test_utils/mocks/mod.rs) and tests. Unstable endpoint paths and expected JSON bodies are usually encoded in mock helpers there.
