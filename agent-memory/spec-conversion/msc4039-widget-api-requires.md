---
tags:
- matrix_spec
- msc_conversion
---
matrix-spec conversion for MSC4039 (content repo via Widget API):
- The Widget API (`fromWidget`/`toWidget`, widgetId etc.) is NOT in matrix-spec. Validator forbade requiring MSC1236; converted anyway instead of blocking.
- Added data/api/client-server/widget_media.yaml: paths /widget/fromWidget/{get_media_config,upload_file,download_file} with operationIds widgetGetMediaConfig/widgetUploadFile/widgetDownloadFile, request/response schemas + WidgetMediaCapabilities (m.upload_file, m.download_file), servers basePath /_matrix/client/v1 (dump-openapi requires servers).
- Any new top-level api/client-server yaml needs `servers` (dump-openapi.py reads api['servers'][0]).
