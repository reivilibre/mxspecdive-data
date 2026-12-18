---
tags:
- matrix_spec
- msc_conversion
---
Unstable prefix names are MSC-specific; don't assume org.matrix.msc<N>. MSC4490 uses `net.codestorm.msc4490.contact` (not org.matrix), so check each MSC's "Unstable prefix" section before writing [[unstable]] blocks. MSC4490 depends on MSC4489 (m.room.contact state event, not in the spec yet) → requires-only conversion.
