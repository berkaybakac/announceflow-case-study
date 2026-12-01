# AnnounceFlow

I built in-store audio for retail staff to run playlists, scheduled announcements and live Windows audio. The 6 October 2026 deployment record lists four locations.

Staff manage playback in a browser. Each Raspberry Pi plays saved audio with the PC offline, following configured trading hours and prayer pauses. The Windows agent streams PC audio to the same speakers.

Customer use is documented from January 2026. As sole engineer, I owned requirements, deployment and field support. Sender and receiver telemetry helped me diagnose interruptions. Field updates preserved music and schedules.

**Stack** · Python, Flask, SQLite, Linux (Raspberry Pi), Windows, UDP.

One store logged audio activity on **126 dates** from 25 July through the morning of 28 November 2026.

[Production results](#what-the-stores-logged) · [Architecture](#how-a-store-runs) · [Design decisions](docs/decisions.md) · [Source and setup](https://github.com/berkaybakac/announceflow)

## What the stores logged

| Store use in 2026 | What the logs show |
| --- | --- |
| Playlists | **2,719 playlist track starts**. One store logged 2,169 on 64 dates (6 July–3 October), the other 550 (25 July–28 November morning). |
| Announcements | At one store, **124 catalogued scheduled dispatches** matched player-start logs by filename within ten seconds (28 July–28 November morning). By 6 October, that store had logged **71 scheduled dispatches on 71 dates**. Its snapshot showed one daily 09:00 rule. |
| Prayer pauses | **227 playlist-state saves for prayer pauses** across two stores, 6 July–3 October and 25 July–6 October, respectively. |
| Live audio | **656.5 streaming hours across 682 sessions** reconstructed from a separate returned pilot’s application log, 13 March–24 August. |

Activity means a playlist start, catalogued announcement dispatch or grouped stream start.

[How I checked the dispatches](docs/operations.md#field-observability-and-diagnostics)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/operator-panel-dark.png">
  <img src="assets/operator-panel.png" alt="The timeline marks two noon announcements. The player shows music in progress and the upcoming list names both announcements.">
</picture>

*In the real panel with sample media, staff can see both noon announcements in the upcoming list while the current track plays.* [Compare both themes](assets/panel-light-dark.png)

## How a store runs

| Part | What it does |
| --- | --- |
| Browser panel | Staff upload and preview media, select or shuffle playlists, set volume and see overlaps on day and week timelines. |
| Pi service | Flask serves the panel. SQLite holds media metadata, schedules and playback settings. The scheduler arbitrates the store speaker. |
| Windows agent | Staff control playback and stream system audio. The agent checks the saved installation ID when rediscovering a Pi. |
| Audio output | The Pi plays local files or feeds live audio through FFmpeg to the same speakers, without recording it. |

```mermaid
%%{init: {"flowchart": {"diagramPadding": 32}}}%%
flowchart TB
    B["Staff browser"] -->|HTTP controls| P["Pi service"]
    W["Windows agent"] <-->|HTTP control and heartbeat| P
    W -->|UDP audio| R["Pi receiver · FFmpeg"]
    P -->|Start or pause| R
    P --> L["Scheduler and local player"]
    L --> S["Store speakers"]
    R --> S
```

*HTTP carries controls and sender status. UDP carries live audio.*

## Five engineering decisions

1. **Keep playback intent through restart.** I save the playlist index and operator intent separately from the audio process. When policy allows, the Pi tries the saved index among the available tracks, or the first track if the index is out of range. A deliberate Stop survives. [Restore logic][restore] · [Operator-stop test][stop-test]
2. **Share the speaker.** I queue simultaneous announcements with deadlines and check trading hours and cached prayer times before playback resumes. An announcement can interrupt a live stream. [Queue][queue] · [Silence policy][silence] · [Prayer-pause test][hold-test]
3. **Bound live audio recovery.** The default 1,470-byte audio payload fits a 1,500-byte link MTU with ordinary IPv4 and UDP headers. Recovery observes by default. Opt-in restarts are capped and recheck operator Stop. [Packet sizing][packet] · [Size test][size-test] · [Recovery check][recover] · [Stop-race test][race-test]
4. **Make field reports follow the stream.** I put sender and receiver telemetry on an incident timeline and group receiver restarts by stream ID for usage reports. [Grouping logic][group] · [Interrupted-stream test][group-test]
5. **Upgrade a working store in place.** I ship remote updates that preserve music and schedules in their standard locations and test startup migrations against two shipped schemas. Windows CI requires the packaged self-test to exit zero and report a pass. [Deploy profile][profile] · [Exclusion test][exclude-test] · [Migrations][migrate] · [Upgrade fixtures][upgrade-test]

## How I work

I own the design and release decisions, use coding agents under repository rules, and review their changes against tests that exercise the failures I see in the field.

[Architecture](docs/architecture.md) · [Decisions](docs/decisions.md) · [Diagnostics and releases](docs/operations.md) · [Source](https://github.com/berkaybakac/announceflow)

[Kadans](https://github.com/berkaybakac/kadans-case-study) succeeded AnnounceFlow. [Tellal](https://github.com/berkaybakac/tellal-case-study) voices Kadans announcements.

[restore]: https://github.com/berkaybakac/announceflow/blob/main/main.py#L136
[stop-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_startup_playlist_restore.py#L229
[queue]: https://github.com/berkaybakac/announceflow/blob/main/scheduler.py#L788
[silence]: https://github.com/berkaybakac/announceflow/blob/main/services/silence_policy.py#L67
[hold-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_announcement_queue_backlog.py#L117
[packet]: https://github.com/berkaybakac/announceflow/blob/main/agent/stream_client.py#L144
[size-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_stream_client_config.py#L67
[recover]: https://github.com/berkaybakac/announceflow/blob/main/services/stream_service.py#L617
[race-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_xrun_auto_restart.py#L546
[group]: https://github.com/berkaybakac/announceflow/blob/main/scripts/usage_report.py#L190
[group-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_usage_report.py#L97
[profile]: https://github.com/berkaybakac/announceflow/blob/main/deploy.sh#L63
[exclude-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_deploy_profiles.py#L15
[migrate]: https://github.com/berkaybakac/announceflow/blob/main/database/__init__.py#L257
[upgrade-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_db_upgrade_from_old_versions.py#L33
