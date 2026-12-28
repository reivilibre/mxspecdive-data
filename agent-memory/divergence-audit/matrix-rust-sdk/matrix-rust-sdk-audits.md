---
tags:
- matrix_rust_sdk
- ruma
- sandbox
---
For Matrix Rust SDK audits: Ruma crates (ruma-client-api, ruma-common) are external deps; their sources are NOT on disk in the sandbox and there is no cargo/rustc/network. Infer Ruma request/response types, wire field names and serde renames from SDK usages, mocks (crates/matrix-sdk/src/test_utils/mocks/mod.rs) and tests. Unstable endpoint paths and expected JSON bodies are usually encoded in mock helpers there.

Widget API lives in crates/matrix-sdk/src/widget/: capabilities in capabilities.rs (Capabilities struct, permission constants, Serialize/Deserialize impls), fromWidget actions in machine/from_widget.rs (FromWidgetRequest enum, serde rename per action), toWidget actions in machine/to_widget.rs (ToWidgetRequest impls), dispatch in machine/mod.rs process_from_widget_request, advertised widget API versions in ApiVersion + SupportedApiVersionsResponse::new (from_widget.rs). The widget README lists supported MSCs.