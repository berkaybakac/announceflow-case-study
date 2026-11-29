# Architecture

## Where playback lives

Closing the browser or disconnecting the Windows PC leaves the store’s saved music and schedule on its Pi. A Python service starts the player and scheduler, serves the Flask panel through Waitress and keeps the catalog, playlist order, volume and schedule in SQLite. Staff can select tracks, shuffle the library or set a recurring announcement. At upload, the Pi inspects the audio codec and verifies any conversion before adding the file to the catalog. A regression supplies a file whose converted audio still has the wrong codec and checks that the upload is rejected. [Service startup][boot] · [Upload validation][upload] · [Conversion test][codec-test]

## From a timetable to the speaker

Consider two announcements due at noon while a playlist is playing. Staff can see the overlap in the day view. The scheduler admits both announcements, removes duplicate occurrences and orders them by due time, then by arrival. A minimum gap separates consecutive announcements. A prayer window can hold a pending entry until the window closes, subject to the entry’s deadline. A conflicting music schedule is rejected when entered. The week view also shows where an overnight slot continues into the next day. [Schedule validation][conflict] · [Queue ordering test][queue-test] · [Timeline projection][slots] · [Midnight test][midnight]

If prayer time interrupts a playlist, the Pi saves its position. When the quiet period ends, music can continue with the next track. Pressing Stop during the pause cancels that return. [Prayer pause][prayer] · [Next-track test][next-test] · [Stop during silence][quiet-test]

An announcement can also interrupt live audio. The scheduler waits for that announcement’s completion signal and checks whether silence is due before asking the receiver to resume. A shared “playing” flag could already refer to the next track when the worker checks it. The completion signal remains observable even if it arrives before the wait begins. [Resume worker][resume] · [Early completion test][event-test]

## From the Windows desktop to the same speaker

The desktop agent uses WASAPI loopback to capture audio already playing on the PC. It converts the samples to mono, 16-bit PCM at 44.1 kHz and sends them over the LAN. FFmpeg on the Pi receives the UDP stream and writes it to ALSA. Staff can therefore play a live source without importing it into the store’s music library. [Capture loop][capture] · [Receiver output][output] · [Wire-format test][format-test]

HTTP carries playback commands and heartbeats separately. When the agent rediscovers a Pi, it compares the remembered installation ID when one is available. This gives staff a way back to the same installation after an address change, at the cost of declining an otherwise reachable Pi with a different identity. [Agent discovery][discovery] · [Identity mismatch test][identity-test]

[Case study](../README.md) · [Design decisions](decisions.md)

[boot]: https://github.com/berkaybakac/announceflow/blob/main/main.py#L124
[upload]: https://github.com/berkaybakac/announceflow/blob/main/routes/media_routes.py#L218
[codec-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_media_upload.py#L296
[conflict]: https://github.com/berkaybakac/announceflow/blob/main/routes/schedule_routes.py#L85
[queue-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_announcement_queue_backlog.py#L322
[slots]: https://github.com/berkaybakac/announceflow/blob/main/services/slot_map_service.py#L244
[midnight]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_slot_map_service.py#L278
[resume]: https://github.com/berkaybakac/announceflow/blob/main/scheduler.py#L1419
[event-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_scheduler_resume_worker.py#L89
[capture]: https://github.com/berkaybakac/announceflow/blob/main/agent/stream_client.py#L713
[output]: https://github.com/berkaybakac/announceflow/blob/main/_stream_receiver.py#L1196
[format-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_stream_client.py#L468
[discovery]: https://github.com/berkaybakac/announceflow/blob/main/agent/agent.py#L736
[identity-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_agent_discovery_identity.py#L85
[prayer]: https://github.com/berkaybakac/announceflow/blob/main/scheduler.py#L1233
[next-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_prayer_pause_resume.py#L133
[quiet-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_prayer_pause_resume.py#L157
