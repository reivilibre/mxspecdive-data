---
tags:
- conventions
- matrix_spec
---
matrix-spec source has no OpenAPI/event-schema files for SSSS (m.secret_storage.*, AesHmacSha2KeyDescription, m.pbkdf2 passphrase): they are only Markdown tables in content/client-server-api/modules/secrets.md. Conversions touching those must use `document`/`quote` blocks, since content/ is not to be edited and data/ has no such definitions.