MSC3662 (widgets share user mxids via a new `mxid_share` fromWidget action + capability) → requires-only conversion: `requires = [2762]`.
- Adds only a widget `fromWidget` action (`mxid_share` with `users`/`action_hint`) and a negotiated widget capability; the whole Widget API (MSC2762) is absent from /work/spec (no widget module, no fromWidget/toWidget schemas). MSC2931 is only mentioned for context.
- Unstable action name is `uk.half-shot.mscXXXX.mxid_share` (placeholder XXXX in the MSC text, weird namespace).
