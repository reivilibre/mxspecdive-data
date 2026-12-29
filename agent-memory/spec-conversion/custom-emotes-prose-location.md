---
tags:
- msc_conversion
---
Custom emotes (`data-mx-emoticon` `<img>` attributes) are specified only as prose in content/client-server-api/modules/image_packs.md under "##### Sending custom emoticons"; the `img` attribute allow-list is a markdown table in content/client-server-api/modules/instant_messaging.md. No event schemas describe them (formatted_body is HTML in a plain string property). A prose-only [[block]] uses `document` + `quote` (exact substring) at top level.