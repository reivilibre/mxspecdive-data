---
tags:
- msc4263
- msc_conversion
- matrix_spec
---
matrix-spec conversion for MSC4263 (prevent MXID enumeration via key queries):
- Behaviour-only MSC, no new endpoints/events/fields (unstable prefix "None"): conversion.toml has notes + one [[block]] only.
- CS key query: data/api/client-server/keys.yaml POST /keys/query (queryKeys) description edited.
- SS key query: data/api/server-server/user_keys.yaml POST /user/keys/query (queryUserEncryptionKeys) description edited + new `403` response (`$ref: ../client-server/definitions/errors/error.yaml`, example M_FORBIDDEN), mirroring query.yaml /query/profile's 403.
- Block anchored on the paragraph ending "...proxied through to the client." of the "## End-to-End Encryption" section in content/server-server-api.md (the paragraph preceding the `user_keys` shortcode). Server-side prose was NOT edited, only the block.
- Validation: check-openapi-sources.py exit 0.