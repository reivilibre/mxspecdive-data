# MSC2943: return an event ID from membership endpoints

The MSC adds a required `event_id` string property (`format: mx-event-id`,
`pattern: "^\\$"`) to the 200 response of the client-server membership
endpoints. All are in existing v3 files under `data/api/client-server/`:

- `inviting.yaml`: POST /rooms/{roomId}/invite (`inviteUser`)
- `joining.yaml`: POST /rooms/{roomId}/join (`joinRoomById`), POST /join/{roomIdOrAlias} (`joinRoom`) — keeps `room_id`
- `leaving.yaml`: POST /rooms/{roomId}/leave (`leaveRoom`)
- `kicking.yaml`: POST /rooms/{roomId}/kick (`kick`)
- `banning.yaml`: POST /rooms/{roomId}/ban (`ban`), POST /rooms/{roomId}/unban (`unban`)
- `third_party_membership.yaml`: POST /rooms/{roomId}/invite (`inviteBy3PID`) — `event_id` is the m.room.third_party_invite event (or m.room.member if the identity server knew the MXID)

Only unstable name in the MSC is `org.matrix.msc2943.event_id` in place of the `event_id` response field of those operations (no new endpoints, no new events, no blocks; prose in content/ untouched).
The MSC does not say what the event ID is when the server creates no new event (e.g. already invited), so the descriptions don't invent one.
