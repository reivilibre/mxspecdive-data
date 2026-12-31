---
tags:
- matrix_spec
- msc_conversion
---
Unstable prefix names are MSC-specific; don't assume org.matrix.msc<N>. MSC4490 uses `net.codestorm.msc4490.contact` (not org.matrix), so check each MSC's "Unstable prefix" section before writing [[unstable]] blocks. MSC4489 (m.room.contact state event) is in /work/spec, so MSC4490 no longer needs a requires-only conversion: it adds an optional `contact` property to the 403 error responses of join/knock endpoints (S2S make_join, send_join, make_knock, send_knock; C-S join/knock), via a shared definition data/api/client-server/definitions/room_contact.yaml and allOf-wrapped error schema.