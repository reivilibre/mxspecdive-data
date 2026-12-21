---
tags:
- msc_conversion
- matrix_spec
---
Media/content repository APIs:
- data/api/client-server/content-repo.yaml = legacy v3 endpoints, servers basePath `/_matrix` (paths `/media/v3/upload` [uploadContent], `/media/v3/upload/{serverName}/{mediaId}` [put; uploadContentToMXC], `/media/v1/create` [createContent], `/media/v3/download/{serverName}/{mediaId}` [getContent], `/media/v3/download/{serverName}/{mediaId}/{fileName}` [getContentOverrideName], `/media/v3/thumbnail/...`, `/media/v3/preview_url`, `/media/v3/config`).
- authed-content-repo.yaml = authenticated v1 equivalents, basePath `/_matrix/client/v1` (getContentAuthed, getContentOverrideNameAuthed, getContentThumbnailAuthed, getUrlPreviewAuthed, getConfigAuthed). Upload/create have no authed variant.
- Prose: content/client-server-api/modules/content_repo.md (both files included by http-api shortcodes there; Client behaviour section has the endpoints).
- Download operations exist in both v3 and authed forms, plus {fileName} override variants: a download-behaviour change usually applies to all four. Upload/create exist only in content-repo.yaml.
