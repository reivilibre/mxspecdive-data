---
tags:
- matrix_spec
- msc_conversion
---
Published room directory schema:
- The chunk object is data/api/client-server/definitions/public_rooms_chunk.yaml (title "PublishedRoomsChunk"), used by definitions/public_rooms_response.yaml (CR GET/POST /publicRooms and SS GET/POST /publicRooms) and by definitions/room_summary.yaml (allOf) -> CR GET /room_summary/{roomIdOrAlias} and CR+SS GET /hierarchy/{roomId}.
- Adding a required property to the chunk therefore also requires adding it to the response examples in room_summary.yaml and space_hierarchy.yaml (both APIs), or check-openapi-sources.py fails.