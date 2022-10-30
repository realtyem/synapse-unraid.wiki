## Endpoint map

| worker | Servlet | Endpoint |
| --- | --- | --- |
| user_dir | [`UserDirectorySearchRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/user_directory.py#L32) | `^/_matrix/client/(api/v1\|r0\|v3\|unstable)/user_directory/search$` |
| media_repository | [`MediaRepositoryResource`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/media/v1/media_repository.py#L1049) | `^/_matrix/media/` |
| | [`PurgeMediaCacheRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/admin/media.py#L214) | `^/_synapse/admin/v1/purge_media_cache$` |
| | [`ListMediaInRoom`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/admin/media.py#L195) | `^/_synapse/admin/v1/room/.*/media.*$` |
| | [`QuarantineMediaInRoom`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/admin/media.py#L38) | ⬆️ <sub>^/_synapse/admin/v1/room/.\*/media/quarantine$</sub> |
| | | <sub>*Replaces: ^/_synapse/admin/v1/quarantine_media/.\*$*</sub> |
| | [`UserMediaRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/admin/media.py#L332)| `^/_synapse/admin/v1/user/.*/media.*$` |
| | [`QuarantineMediaByUser`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/admin/media.py#L69) | ⬆️  <sub>^/_synapse/admin/v1/user/.\*/media/quarantine$</sub> |
| | [`DeleteMediaByID`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/admin/media.py#L246) | `^/_synapse/admin/v1/media/.*$` |
| | [`DeleteMediaByDateSize`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/admin/media.py#L276) | ⬆️ <sub>^/_synapse/admin/v1/media/.\*/delete$</sub> |
| | [`QuarantineMediaByID`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/admin/media.py#L96) | ⬆️ <sub>^/_synapse/admin/v1/media/quarantine/.\*$</sub> |
| | [`UnquarantineMediaByID`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/admin/media.py#L125) | ⬆️ <sub>^/_synapse/admin/v1/media/unquarantine/.\*$</sub> |
| | [`ProtectMediaByID`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/admin/media.py#L151) | ⬆️ <sub>^/_synapse/admin/v1/media/protect/.\*$</sub> |
| | [`UnprotectMediaByID`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/admin/media.py#L173) | ⬆️ <sub>^/_synapse/admin/v1/media/unprotect/.\*$</sub> |
| synchrotron | [`SyncRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/sync.py#L52)| `^/_matrix/client/(v2_alpha\|r0\|v3)/sync$` |
| | [`EventStreamRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/events.py#L33)| `^/_matrix/client/(api/v1\|v2_alpha\|r0\|v3)/events$` |
| | [`EventRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/events.py#L78) | ⬆️ <sub>^/_matrix/client/(api/v1\|v2_alpha\|r0\|v3)/events/(?P<event_id>[^/]*)$</sub> |
| | [`InitialSyncRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/initial_sync.py#L29) | `^/_matrix/client/(api/v1\|r0\|v3)/initialSync$` |
| | | ^/_matrix/client/(api/v1\|r0\|v3)/rooms/[^/]+/initialSync$ |
| client_reader | | ^/_matrix/client/(api/v1\|r0\|v3|unstable)/publicRooms$ |
| | [`JoinedRoomMemberListRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/room.py#L610) | *Deprecated: `^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/joined_members$`* |
| | | *Deprecated: ⬆️ <sub>^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/(?P<room_id>[^/]\*)/joined_members$</sub>* |
| | | Use: /members?membership=join? instead |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/context/.\*$ |
| | [`RoomMemberListRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/room.py#L555) | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/members$ |
| | | ⬆️ <sub>^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/(?P<room_id>[^/]*)/members$</sub> |
| | [`RoomStateEventRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/room.py#L173) | `^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/state$` |
| | | ⬆️ <sub>^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/(?P<room_id>[^/]\*)/state/(?P<event_type>[^/]\*)$</sub> |
| | | ⬆️ <sub>^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/(?P<room_id>[^/]\*)/state/(?P<event_type>[^/]\*)/(?P<state_key>[^/]\*)$</sub> |
| | | ^/_matrix/client/v1/rooms/.\*/hierarchy$ |
| | | ^/_matrix/client/(v1\|unstable)/rooms/.\*/relations/ |
| | | ^/_matrix/client/v1/rooms/.\*/threads$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/login$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/account/3pid$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/account/whoami$ |
| | | ^/_matrix/client/versions$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/voip/turnServer$ |
| | | ^/_matrix/client/(r0\|v3\|unstable)/register$ |
| | | ^/_matrix/client/(r0\|v3\|unstable)/auth/.\*/fallback/web$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/messages$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/event |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/joined_rooms |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable/.\*)/rooms/.\*/aliases |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/search |
| event_creator | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/redact |
| | [`RoomSendEventRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/room.py#L316) | `^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/send` |
| | | ⬆️ <sub>^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/(?P<room_id>[^/]\*)/send/(?P<event_type>[^/]\*)</sub>
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/(join\|invite\|leave\|ban\|unban\|kick)$ |
| | [`JoinRoomAliasServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/room.py#L379)| ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/join/ |
| | | ⬆️ <sub>^/_matrix/client/(api/v1\|r0\|v3\|unstable)/join/(?P<room_identifier>[^/]\*)</sub>
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/profile/ |
| | | ^/_matrix/client/(v1\|unstable/org.matrix.msc2716)/rooms/.\*/batch_send |
| frontend_proxy | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/keys/upload |
| account_data | | ^/_matrix/client/(r0\|v3\|unstable)/.\*/tags |
| | | ^/_matrix/client/(r0\|v3\|unstable)/.\*/account_data |
| presence | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/presence/ |
| receipts | | ^/_matrix/client/(r0\|v3\|unstable)/rooms/.\*/receipt |
| | | ^/_matrix/client/(r0\|v3\|unstable)/rooms/.\*/read_markers |
| to_device | | ^/_matrix/client/(r0\|v3\|unstable)/sendToDevice/ |
| typing | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/typing |
| federation_reader | | ^/_matrix/federation/(v1\|v2)/event/ |
| | | ^/_matrix/federation/(v1\|v2)/state/ |
| | | ^/_matrix/federation/(v1\|v2)/state_ids/ |
| | | ^/_matrix/federation/(v1\|v2)/backfill/ |
| | | ^/_matrix/federation/(v1\|v2)/get_missing_events/ |
| | | ^/_matrix/federation/(v1\|v2)/publicRooms |
| | | ^/_matrix/federation/(v1\|v2)/query/ |
| | | ^/_matrix/federation/(v1\|v2)/make_join/ |
| | | ^/_matrix/federation/(v1\|v2)/make_leave/ |
| | | ^/_matrix/federation/(v1\|v2)/send_join/ |
| | | ^/_matrix/federation/(v1\|v2)/send_leave/ |
| | | ^/_matrix/federation/(v1\|v2)/invite/ |
| | | ^/_matrix/federation/(v1\|v2)/query_auth/ |
| | | ^/_matrix/federation/(v1\|v2)/event_auth/ |
| | | ^/_matrix/federation/(v1\|v2)/exchange_third_party_invite/ |
| | | ^/_matrix/federation/(v1\|v2)/user/devices/ |
| | | ^/_matrix/federation/(v1\|v2)/get_groups_publicised$ |
| | | ^/_matrix/key/v2/query |
| federation_inbound | | ^/_matrix/federation/(v1\|v2)/send/ |
| master | [`RoomCreateRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/room.py#L140) | `^/_matrix/client/(api/v1\|r0\|v3\|unstable)/createRoom` |
| master | [`PublicRoomListRestServlet`](https://github.com/matrix-org/synapse/blob/develop/synapse/rest/client/room.py#L437) | `^/_matrix/client/(api/v1\|r0\|v3\|unstable)/publicRooms$` |
