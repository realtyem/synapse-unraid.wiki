## Endpoint map

| worker | Servlet | Endpoint |
| --- | --- | --- |
| user_dir | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/user_directory/search$ |
| media_repository | | ^/_matrix/media/ |
| | | ^/_synapse/admin/v1/purge_media_cache$ |
| | | ^/_synapse/admin/v1/room/.\*/media.*$ |
| | | ^/_synapse/admin/v1/user/.\*/media.*$ |
| | | ^/_synapse/admin/v1/media/.\*$ |
| | | ^/_synapse/admin/v1/quarantine_media/.\*$ |
| synchrotron | | ^/_matrix/client/(v2_alpha\|r0\|v3)/sync$ |
| | | ^/_matrix/client/(api/v1\|v2_alpha\|r0\|v3)/events$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3)/initialSync$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3)/rooms/[^/]+/initialSync$ |
| client_reader | | ^/_matrix/client/(api/v1\|r0\|v3|unstable)/publicRooms$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/joined_members$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/context/.\*$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/members$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/state$ |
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
| event_creator | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/redact |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/send |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/rooms/.\*/(join\|invite\|leave\|ban\|unban\|kick)$ |
| | | ^/_matrix/client/(api/v1\|r0\|v3\|unstable)/join/ |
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
