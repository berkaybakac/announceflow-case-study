# AnnounceFlow

**A store's music should not stop because someone switched off the office PC. AnnounceFlow is the store audio I built and support as the sole engineer. Staff run playlists, scheduled announcements and live audio from a Windows PC through a browser, and each store's Raspberry Pi keeps playing its saved music and schedule when the PC is off, following trading hours and prayer pauses. It has been in customer use since January 2026, with deployments documented at four locations.**

Live audio over the store network was the hard part. When interruptions were reported, I added telemetry on both the sender and the receiver to see where audio was lost instead of guessing. Receiver recovery only observes by default. When enabled, it spaces out restarts and checks again whether staff have stopped playback. Field updates kept each store's music and schedules. At one store, every scheduled announcement in the logs, 124 of them, started playing within ten seconds of dispatch.

[Production results](#what-the-stores-logged) · [Architecture](#how-a-store-runs) · [Design decisions](docs/decisions.md) · [Source and setup](https://github.com/berkaybakac/announceflow)

## What the stores logged

The earliest documented customer use dates to January 2026. The 6 October 2026 deployment record lists four locations. One store logged audio activity on **126 dates** from 25 July through the morning of 28 November 2026.

| Store use in 2026 | What the logs show |
| --- | --- |
| Playlists | **2,719 playlist track starts**. One store logged 2,169 on 64 dates (6 July–3 October), the other 550 (25 July–28 November morning). |
| Announcements | At one store, **124 catalogued scheduled dispatches** matched player-start logs by filename within ten seconds (28 July–28 November morning). The application log for 25 July through 6 October 2026 recorded **71 catalogued scheduled dispatches on 71 dates**. The 6 October snapshot showed one daily 09:00 rule. |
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

[restore]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/main.py#L136
[stop-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_startup_playlist_restore.py#L229
[queue]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/scheduler.py#L788
[silence]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/services/silence_policy.py#L67
[hold-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_announcement_queue_backlog.py#L117
[packet]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/agent/stream_client.py#L144
[size-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_stream_client_config.py#L67
[recover]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/services/stream_service.py#L617
[race-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_xrun_auto_restart.py#L546
[group]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/scripts/usage_report.py#L190
[group-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_usage_report.py#L97
[profile]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/deploy.sh#L63
[exclude-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_deploy_profiles.py#L15
[migrate]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/database/__init__.py#L257
[upgrade-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_db_upgrade_from_old_versions.py#L33
