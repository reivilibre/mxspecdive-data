---
tags:
- msc_conversion
- matrix_spec
- msc4161
---
matrix-spec conversion for MSC4161 (crypto terminology for non-technical users):
- MSC is UX-only: no endpoints/schemas/events. Instruction was to make spec prose use recommended terms, leaving API endpoints, event types and field/key names unchanged.
- Added "#### Recommended user-facing terminology" section in content/client-server-api/modules/end_to_end_encryption.md right after "#### Recommended client behaviour" (before "#### Key Distribution"), plus small cross-ref notes in modules/secrets.md (SSSS/4S intro) and content/client-server-api/_index.md (org.matrix.cross_signing_reset row).
- Spec note boxes use `{{% boxes/note %}}` ... `{{% /boxes/note %}}`; `added-in` shortcode is `{{% added-in v="1.x" %}}`.
- No aliases in conversion.toml: produce notes only.
