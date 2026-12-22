---
tags:
- msd
- spec_dive
- workflow
---
- Spec checkout is at /spec (content/, data/api/, data/event-schemas/), not /work/spec. /work/out starts empty; write /work/out/ambiguities.toml; every entry needs resolved = false (place it last: `resolved = false` must be the LAST key of each [[ambiguity]]). Quotes must be exact substrings of /work/msc.md (msc.md wraps at ~80 cols: multi-line quotes need \n inside TOML basic string, built by slicing lines). Validate with python3 tomllib + substring check before finishing.
- MSC4243 (account keys) reviewed 2026-12-22: ~15 entries (slug prefix account-key-*). Key spec facts: room v12 currently states "Events must be signed by the server denoted by the sender property"; v5-signing-requirements fragment embedded in v12; invite v2 state_key validation in data/api/server-server/invites-v2.yaml; PDU signatures keyed by entity in definitions/components/pdu_base.yaml; restrict rooms rules rooms/v12.md rule 5.2.2.