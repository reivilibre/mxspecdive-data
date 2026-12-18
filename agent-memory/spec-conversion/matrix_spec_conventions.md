---
tags:
- matrix_spec
- msc_conversion
---
matrix-spec conversion conventions:
- Shared event-schema fragments live in data/event-schemas/ (not schema/): moderation_policy_rule.yaml is `$ref`d by all three m.policy.rule.{user,room,server} content schemas, so it is shared: new fields there apply to all rules (describe "only used in m.policy.rule.user" if the MSC scopes them). Properties are not closed by default in event schemas, so no additionalProperties changes are needed.
- Event sub-variant examples live beside the base example as `m.<event>$<variant>.yaml` with `"$ref": "<event>.yaml"` (or core/state_event.json); e.g. m.room.member$third_party_invite.yaml, m.policy.rule.user$remote_network.yaml. check-event-schema-examples.py strips `$...` to find the schema.
- Validation: from /work/spec run `python3 scripts/check-json-schemas.py`, `check-event-schema-examples.py`, `check-openapi-sources.py` (all exit 0; output is huge, redirect to logs).
- Docs anchors used in descriptions: /appendices/#common-namespaced-identifier-grammar (Common Namespaced Identifier Grammar, 255 chars max, reverse-DNS), /appendices#glob-style-matching.
- The pipeline reads `git diff` (worktree vs index): new files must be marked `git add -N <file>` or they are untracked and missing from the diff; don't leave edits staged.
- check-openapi-sources.py validates each response example against the single declared `schema`; a `oneOf`/`anyOf` union of two object error schemas (error.yaml + a subclass) fails because examples match both. Keep endpoint schema as `definitions/errors/error.yaml` and put code-specific detail in the description + [[block]]; shared reusable responses go under `components.responses` referenced as `$ref: '#/components/responses/<name>'`.
- [[block]]/[[unstable]] `pointer` with `api`+`operation_id` is a JSON Pointer into the resolved *Operation Object* (e.g. `/requestBody/content/application~1json/schema/properties/foo` for a request body field; `/parameters/0` for a parameter). Unstable feature flags in GET /versions `unstable_features` (free-form map) need only a notes entry, no schema change.
- OpenAPI `$ref`s in data/api/<api>/*.yaml are resolved with urljoin against that file's own dir: from server-server use `../client-server/definitions/...` and `../application-service/definitions/...` (one `..`, not two). `../application-service/definitions/{user,location}_batch.yaml` and `../client-server/definitions/protocol.yaml` are reusable from server-server files.
- New federation endpoints go in a new file data/api/server-server/<name>.yaml like data/api/server-server/public_rooms.yaml (basePath /_matrix/federation/v1, `signedRequest` security). Live prose for third-party networks is content/client-server-api/modules/third_party_networks.md; server-server-api.md has no third-party lookup section (a new file is not rendered without an http-api shortcode).
