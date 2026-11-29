# Design decisions

## Playlist resilience after a service restart

A player process exits at the end of a track, when staff press Stop and during service shutdown. Treating all three alike could advance the playlist during shutdown or undo a deliberate stop on boot. I disable automatic advancement before terminating the child process and keep the operator’s last playback choice and track index in SQLite. Restarting at the beginning of the saved track avoids storing a continuous playback offset. One regression makes the child exit during shutdown and checks that the index stays put. Another stops the playlist from the controls and verifies that it stays stopped after restart. [Shutdown path][shutdown] · [Player stop][stop] · [Child-exit test][child-test] · [Operator-stop test][stop-test]

## Share the speaker and honor quiet periods

Rejecting all overlaps would force staff to change the published times of two valid announcements. I admit both to an ordered queue. Each can wait through a prayer pause, but an expired item loses its turn. Closing time suppresses new announcements. On boot, fetching a timetable over the network would delay the first playback decision. The Pi checks trading hours and its dated prayer cache locally. It can use an eligible older entry for a limited period, and the store can choose silence if no usable timetable remains. Tests exercise dispatch after a prayer pause, expiry and the age limit on cached data. [Queue dispatch][dispatch] · [Silence policy][policy] · [Wait and expiry tests][wait-test] · [Offline cache test][cache-test]

## Bound the cost of live audio recovery

Larger UDP datagrams need fewer sends but can fragment on the store LAN. I set the sender default to 735 mono samples per packet. Two bytes per sample leave room for ordinary IPv4 and UDP headers within a 1,500-byte MTU. Receiver buffer underruns need a separate response. Restarting on every spike would itself interrupt playback. Recovery records what it would do by default. When enabled, it waits at least 60 seconds between automatic restarts, allows up to three per hour and rechecks the active session. A test stops the stream just as a restart is about to run. [Packet default][packet] · [Sizing test][size-test] · [Recovery policy][recovery] · [Stop-race test][race-test] · [Hourly budget test][budget-test]

## Use the operator’s session as the unit of measurement

An announcement can stop and relaunch the receiver in the middle of one live stream. Counting each process would give interrupted streams extra weight when assessing audio quality. I group receiver summaries by correlation ID and sum their durations and buffer faults. A segment without an ID stays separate. A test splits one stream across two summaries and checks the grouped count and total hours. The returned pilot predates that reporting method, so its reconstructed figure keeps its original definition. [Usage report][group] · [Grouping test][group-test]

[Case study](../README.md) · [Release engineering and field diagnostics](operations.md)

[shutdown]: https://github.com/berkaybakac/announceflow/blob/main/main.py#L228
[stop]: https://github.com/berkaybakac/announceflow/blob/main/player.py#L756
[child-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_startup_playlist_restore.py#L185
[stop-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_startup_playlist_restore.py#L229
[dispatch]: https://github.com/berkaybakac/announceflow/blob/main/scheduler.py#L1038
[policy]: https://github.com/berkaybakac/announceflow/blob/main/services/silence_policy.py#L67
[wait-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_announcement_queue_backlog.py#L148
[cache-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_prayer_cache_horizon.py#L57
[packet]: https://github.com/berkaybakac/announceflow/blob/main/agent/stream_client.py#L145
[size-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_stream_client_config.py#L67
[recovery]: https://github.com/berkaybakac/announceflow/blob/main/services/stream_service.py#L381
[race-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_xrun_auto_restart.py#L546
[budget-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_xrun_auto_restart.py#L788
[group]: https://github.com/berkaybakac/announceflow/blob/main/scripts/usage_report.py#L190
[group-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_usage_report.py#L97
