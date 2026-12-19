---
tags:
- matrix_spec
- msc_conversion
- capabilities
---
MSC3246 (audio waveform) adds an optional `waveform` field to the `m.audio_details` content block introduced by MSC3927 (extensible-events audio events). Neither `m.audio_details` nor any extensible-event content blocks (MSC1767) exist in the matrix-spec checkout (only the one-off `m.topic`/`m.text` from MSC3765); `m.room.message` is still the classic form only. So it is a requires-only conversion: `requires = [3927]` (MSC1767 implied), no spec edits.