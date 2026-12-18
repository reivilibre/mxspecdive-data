---
tags:
- msd
- spec_dive
- workflow
---
- MSC4161 (crypto terminology for non-technical users) reviewed 2026-12-18: 15 entries in /work/out/ambiguities.toml (slugs invented; no earlier IDs). Mostly undefined-behaviour/unclear-wording: undecryptable three-state selection & re-evaluation, digital identity vs 4S/backup component scope, reset warning scope/mechanism (local only), "confirmed" vs unverified devices, "linked" vs QR login, logout loses keys claim (contradicts soft logout), login reset option preconditions, undefined "secure device", reset vs change recovery key, localisation.
- Spec state: /spec v1.20 already has MSC4147 (changelog v1.15) and MSC4153 recommendations (changelog v1.18, end_to_end_encryption.md ~lines 22-80); backup decryption key rename note ~1411; key backup enabled preference v1.19 (m.key_backup account data ~1464). m.room_key.withheld.yaml (codes m.blacklisted, m.unverified, m.unauthorised, m.unavailable, m.no_olm, m.history_not_shared) in /spec/data/event-schemas/schema; no m.secret_storage.*/m.cross_signing.* schemas.
- TOML quote pitfall: /work/msc.md blockquotes wrap lines as " > "; my whitespace-collapsing regex left " > " in quotes. Normalise with `c = re.sub(r'\s+',' ',text).replace(' > ',' ')` and validate quotes against that; see qn in c2. Also validate with tomllib + exact key set {id,title,category,severity,description,quote,advice,resolved}, resolved=false last in each block.