---
tags:
- msc2438
- msc_conversion
- matrix_spec
---
MSC2438 (local and federated user erasure) conversion:
- CS `erase` on POST /account/deactivate already in spec (MSC4025, v1.10) — leave endpoint unchanged; add a [[block]] on its pointer (deactivateAccount, /requestBody/content/application~1json/schema/properties/erase) for the new federation propagation rule. MSC's `erased` response field is unsettled -> left out.
- New files: data/api/server-server/user_erasure.yaml (POST /user/erase, operationId requestUserErasure, 403 M_FORBIDDEN, signedRequest) and data/api/application-service/erase_user.yaml (POST /users/erase, operationId eraseUser, homeserverAccessToken). No unstable prefix in MSC -> unstable_path = stable_path in [[alias]].
- user_id fields: `format: mx-user-id` + `pattern: "^@"` (pair used across data/api; format alone also occurs).
- Appservice app/v1 and federation v1 files use servers.variables.basePath.default accordingly.
- [[block]] quote must be exact contiguous text including source newlines; a quote spanning 3 source lines needs those newlines.
- Validators from /work/spec: check-openapi-sources.py, check-json-schemas.py, check-event-schema-examples.py all exit 0.