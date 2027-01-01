---
tags:
- msc4409
- msd_review
- spec_dive
---
# MSC4409 (thumbnail behaviour) review notes
- Thumbnail sizes in spec: 32x32 crop, 96x96 crop, 320x240 scale, 640x480 scale, 800x600 scale (content_repo.md "Thumbnails"); servers MUST NOT upscale or return smaller than requested.
- Thumbnail endpoint 400 already exists in OpenAPI for "cannot thumbnail the content".
- Event schemas already have thumbnail_url/thumbnail_file/thumbnail_info (E2EE file uses thumbnail_file).
- Wrote 8 gaps: size for larger images, unbounded non-image thumbnails, 400-on-encrypted wording, encrypted thumbnail fields, rendering preference, small-image omission, format/quality, downscaling guidance conflict.
