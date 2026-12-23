---
tags:
- msc_review
- spec_dive
- msc4223
---
- MSC4223 (error code for disallowing threepid unbinding) reviewed 2026-12-23: 9 gaps in /work/out/ambiguities.toml, all resolved=false, all new IDs (out/ empty). High: denied-response-condition-is-optional (403 described as may be returned; `denied` tied to refusal to proxy, not to the restriction). Medium: deactivate-endpoint-excluded (/account/deactivate takes id_server and returns id_server_unbind_result 200 only; MSC bans `denied` outside a 403); id-server-and-field-presence ("If an `id_server` is supplied" is not a request field; optional in spec); denied-semantics; response-schema-not-specified. Low: other-forbidden-responses, client-handling-of-forbidden, capability-advertising (m.3pid_changes is collection-wide only), rate-limit-429-precedence.
- Spec v1.20: /3pid/delete and /3pid/unbind in data/api/client-server/administrative_contact.yaml L328-468 (200-only schema, enum no-support/success; 429 only listed for /3pid/add, not delete/unbind); account_deactivation.yaml L96-132 (200 enum); IS v2 /3pid/unbind in data/api/identity/v2_associations.yaml L261-371 (403 can mean IS blocks unbinding); error enum not shared outside common codes.
