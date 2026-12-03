# Architecture

## Where playback lives

Closing the browser or disconnecting the PC leaves saved audio and schedules on the Pi. A Python service runs the player and scheduler and serves Flask through Waitress. SQLite stores catalog metadata, playlist order, volume and schedules. Staff select tracks, shuffle the library or schedule an announcement. Uploads probe the codec and verify conversions before cataloguing the file. A test rejects a conversion that still has the wrong codec. [Service startup][boot] · [Upload validation][upload] · [Conversion test][codec-test]

## From a timetable to the speaker

Consider two announcements due at noon while a playlist is playing. Staff can see the overlap in the day view. The scheduler admits both announcements, removes duplicate occurrences and orders them by due time, then by arrival. A minimum gap separates consecutive announcements. A prayer window can hold a pending entry until the window closes, subject to the entry’s deadline. A conflicting music schedule is rejected when entered. The week view also shows where an overnight slot continues into the next day. [Schedule validation][conflict] · [Equal-time ordering test][queue-test] · [Timeline projection][slots] · [Midnight test][midnight]

If prayer time interrupts a playlist, the Pi saves its position. When the quiet period ends, music can continue with the next track. Pressing Stop during the pause cancels that return. [Prayer pause][prayer] · [Next-track test][next-test] · [Stop during silence][quiet-test]

An announcement can interrupt live audio. The resume worker waits for its completion signal or a timeout, then checks silence policy and whether the session is still eligible to resume. The signal can already be set when the worker starts. [Resume worker][resume] · [Early completion test][event-test]

## From the Windows desktop to the same speaker

The desktop agent uses WASAPI loopback to capture audio already playing on the PC. It converts the samples to mono, 16-bit PCM at 44.1 kHz and sends them over the LAN. FFmpeg on the Pi receives the UDP stream and writes it to ALSA. Staff can therefore play a live source without importing it into the store’s music library. [Capture loop][capture] · [Receiver output][output] · [Wire-format test][format-test]

HTTP carries playback commands and heartbeats separately. When the agent rediscovers a Pi, it compares the remembered installation ID when one is available. This gives staff a way back to the same installation after an address change, at the cost of declining an otherwise reachable Pi with a different identity. [Agent discovery][discovery] · [Identity mismatch test][identity-test]

[Case study](../README.md) · [Design decisions](decisions.md)

[boot]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/main.py#L124
[upload]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/routes/media_routes.py#L242-L255
[codec-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_media_upload.py#L296
[conflict]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/routes/schedule_routes.py#L86
[queue-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_schedule_conflicts.py#L406
[slots]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/services/slot_map_service.py#L244
[midnight]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_slot_map_service.py#L278
[resume]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/scheduler.py#L1419
[event-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_scheduler_resume_worker.py#L89
[capture]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/agent/stream_client.py#L713
[output]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/_stream_receiver.py#L1226
[format-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_stream_client.py#L379-L387
[discovery]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/agent/agent.py#L791-L797
[identity-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_agent_discovery_identity.py#L85
[prayer]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/scheduler.py#L1233
[next-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_prayer_pause_resume.py#L133
[quiet-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_prayer_pause_resume.py#L157
