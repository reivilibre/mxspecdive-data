---
tags:
- msc_conversion
- matrix_spec
---
MSC4333 (moderation bot config) conversion: MSC4332 (in-room bot commands) is NOT in the spec — no `m.bot.commands` event, no bot command template schema, no `m.bot.*` events at all. MSC4333 adds only the `m.bot.moderation_config` state event whose `use` strings are MSC4332 command templates, and restates no template syntax, so it was converted without a `requires`: schema covers the event and its fields in MSC4333's own terms, gap recorded in notes. Like m.invite_permission_config, the event is a state event (allOf core-event-schema/state_event.yaml) though `event` shortcode would render it under cs-module; state_key is the bot's user ID.
