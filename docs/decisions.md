# Design decisions

## Playlist resilience after a service restart

A player process exits at the end of a track, when staff press Stop and during service shutdown. Treating all three alike could advance the playlist during shutdown or undo a deliberate stop on boot. I disable automatic advancement before terminating the child process and keep the operator’s last playback choice and track index in SQLite. On boot I try the saved index among available tracks, which avoids storing a playback offset. One regression makes the child exit during shutdown and checks that the index stays put. Another calls the player’s stop method and verifies that startup leaves the playlist stopped. [Shutdown path][shutdown] · [Player stop][stop] · [Child-exit test][child-test] · [Operator-stop test][stop-test]

## Share the speaker and honor quiet periods

I queue overlapping announcements by due time so staff can keep the published schedule. A queued item can wait through prayer silence until its deadline. The Pi suppresses new announcements after closing. At boot it checks trading hours and the local prayer cache. It accepts eligible older entries within a time limit and can enforce silence without a usable timetable. Tests cover dispatch after prayer, expiry and the cache age limit. [Queue dispatch][dispatch] · [Silence policy][policy] · [Dispatch after prayer][wait-test] · [Expiry][expiry-test] · [Offline cache test][cache-test]

## Bound the cost of live audio recovery

Larger UDP datagrams need fewer sends but can fragment on the store LAN. I set the sender default to 735 mono samples per packet. Two bytes per sample leave room for ordinary IPv4 and UDP headers within a 1,500-byte MTU. Receiver buffer underruns need a separate response. Restarting on every spike would itself interrupt playback. Recovery records what it would do by default. When enabled, it waits at least 60 seconds between automatic restarts, allows up to three per hour and rechecks the active session. A test stops the stream just as a restart is about to run. [Packet default][packet] · [Sizing test][size-test] · [Recovery policy][recovery] · [Stop-race test][race-test] · [Hourly budget test][budget-test]

## Use the operator’s session as the unit of measurement

I group receiver segments by stream ID to count an interrupted stream once. Durations and buffer faults add together. A segment without an ID stays separate. The 6 October 2026 field dump grouped 96 receiver segments into 82 streams with unchanged total duration. The returned pilot’s estimate uses its original session definition. [Usage report][group] · [Grouping test][group-test]

[Case study](../README.md) · [Release engineering and field diagnostics](operations.md)

[shutdown]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/main.py#L228
[stop]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/player.py#L772
[child-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_startup_playlist_restore.py#L185
[stop-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_startup_playlist_restore.py#L229
[dispatch]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/scheduler.py#L1038
[policy]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/services/silence_policy.py#L67
[wait-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_announcement_queue_backlog.py#L117
[expiry-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_announcement_queue_backlog.py#L170
[cache-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_prayer_cache_horizon.py#L57
[packet]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/agent/stream_client.py#L144
[size-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_stream_client_config.py#L67
[recovery]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/services/stream_service.py#L381
[race-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_xrun_auto_restart.py#L546
[budget-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_xrun_auto_restart.py#L788
[group]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/scripts/usage_report.py#L190
[group-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_usage_report.py#L97
