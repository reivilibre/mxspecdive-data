---
tags:
- spec_dive
- msd
- workflow
---
- Spec-dive "area" review (not an MSC): input is /work/area.md (extracted prose), resolved operation schemas at /work/schemas/operations/client-server/<operation_id>.json, full checkout at /spec (content/, data/api/). Output /work/out/ambiguities.toml; quotes must be exact single-line substrings of /work/area.md; schema gaps use api + operation_id + JSON Pointer validated against the resolved JSON.
- Content repository area (reviewed 2027-01-01, 23 entries, all resolved=false): media prose source content/client-server-api/modules/content_repo.md; OpenAPI sources data/api/client-server/{content-repo,authed-content-repo}.yaml and data/api/server-server/content_repository.yaml; errors defined in data/api/client-server/definitions/errors/{error,rate_limited}.yaml; OpenGraph preview has no other spec text anywhere.
- Content repo specific code facts: `M_NOT_YET_UPLOADED` and `M_CANNOT_OVERWRITE_MEDIA` are used only in the media YAML descriptions; `m.upload.size` is described only in getConfig/getConfigAuthed; `m.preview_url` capability prose is in content/client-server-api/_index.md ~L3117-3146 (v1.20); the deprecated getConfig/getUrlPreview schemas still list no 403.
