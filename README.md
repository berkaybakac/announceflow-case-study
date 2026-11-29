# AnnounceFlow

AnnounceFlow is the in-store audio system I built so retail stores can run music and announcements locally; its 6 October 2026 deployment record listed four locations. Staff choose playlists and schedule announcements in a browser. Each store’s Raspberry Pi keeps the timetable, observes trading hours and pauses music for prayer, even with the Windows PC offline. When staff want live audio, the PC can send whatever is playing straight to the store speakers.

I was the sole engineer from requirements through deployment and field support. The first documented business use was in January 2026.

## What the stores logged

| Use | Field result |
| --- | --- |
| Music | **2,719 playlist track starts** across two stores. The 6 October 2026 review found 2,169 on 64 dates at one store. A second store logged 550 from 25 July through the morning of 28 November 2026. The two cutoffs differ. |
| Scheduling | **71 scheduled announcement dispatches on 71 distinct dates** at the second store by 6 October 2026. Its schedule that day held one active rule for 09:00 daily. |
| Prayer-time silence | **227 logged playlist pauses for prayer times** across those stores, logged from 6 July to 3 October at the first and 25 July to 6 October 2026 at the second. |
| Live audio | **656.5 hours across 682 sessions** on a returned pilot. I reconstructed its duration and session count from application logs covering 13 March to 24 August 2026. |

A later field analysis found audio activity at the second store on **126 distinct dates** from 25 July through the morning of 28 November 2026. Each date had a playlist start, a scheduled announcement dispatch or a live stream start.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/operator-panel-dark.png">
  <img src="assets/operator-panel.png" alt="The timeline marks two noon announcements. The player shows music in progress and the upcoming list names both announcements.">
</picture>

*In the real panel with sample media, staff can see both noon announcements in the upcoming list while the current track plays.* [Compare both themes](assets/panel-light-dark.png)

## How a store runs

| Part | What it does |
| --- | --- |
| Browser panel | Staff upload music and announcements, choose an ordered or shuffled playlist, set volume and check the day or week for overlapping schedules. |
| Pi service | Flask serves the panel. SQLite holds the catalog, schedules and playback choices. The local scheduler decides what can take the speaker and when music can resume. |
| Windows agent | Staff can control playback or start a live stream. The agent captures the PC’s system sound and compares the remembered installation ID when rediscovering a Pi. |
| Audio output | The Pi plays its local files or feeds the arriving live audio through FFmpeg to the same speaker output. Live audio needs no recording on the Pi. |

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

*HTTP carries commands and sender status. Only the Windows agent sends live audio over UDP.*

## Five engineering decisions

1. **Remember why music stopped.** Saving an inactive playlist every time the audio process exits would turn a service restart into a staff decision. I save the track index and operator intent. An eligible track starts again from its beginning, while a deliberate stop survives reboot. [Restore logic][restore] · [Operator-stop test][stop-test]
2. **Give announcements a turn at the speaker.** Rejecting every overlap would make staff move a valid noon announcement. I let simultaneous announcements queue, with a deadline for each. Before playback resumes, the Pi checks trading hours and locally cached prayer times. A test holds a queued announcement through a prayer pause. [Queue][queue] · [Silence policy][silence] · [Prayer-pause test][hold-test]
3. **Keep live audio packets small and recovery bounded.** Larger packets save sends but risk fragmentation. The default carries 1,470 bytes of audio, small enough for a 1,500-byte MTU with ordinary IPv4 and UDP headers. Optional recovery limits restarts and rechecks for a staff stop before acting. [Packet sizing][packet] · [Size test][size-test] · [Recovery check][recover] · [Stop-race test][race-test]
4. **Count the stream staff started.** Counting every receiver restart would inflate usage after an interruption. In one October 2026 dump, joining segments by stream ID turned 96 segments into 82 streams with the same total duration. [Grouping logic][group] · [Interrupted-stream test][group-test]
5. **Upgrade a working store in place.** Replacing the whole installation would make staff rebuild their library and schedules. Field updates preserve store files, and startup upgrades older SQLite schemas. Tests check the deployment exclusions and run initialization twice against two shipped schemas. [Deploy profile][profile] · [Exclusion test][exclude-test] · [Migrations][migrate] · [Upgrade fixtures][upgrade-test]

## How I work

I own the design and release decisions, use coding agents under repository rules, and review their changes against tests that exercise the failures I see in the field.

[Architecture](docs/architecture.md) · [Design decisions](docs/decisions.md) · [Field diagnostics and release engineering](docs/operations.md) · [Source repository](https://github.com/berkaybakac/announceflow)

[Kadans](https://github.com/berkaybakac/kadans-case-study) is AnnounceFlow’s successor.

[restore]: https://github.com/berkaybakac/announceflow/blob/main/main.py#L136
[stop-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_startup_playlist_restore.py#L229
[queue]: https://github.com/berkaybakac/announceflow/blob/main/scheduler.py#L788
[silence]: https://github.com/berkaybakac/announceflow/blob/main/services/silence_policy.py#L67
[hold-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_announcement_queue_backlog.py#L119
[packet]: https://github.com/berkaybakac/announceflow/blob/main/agent/stream_client.py#L145
[size-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_stream_client_config.py#L67
[recover]: https://github.com/berkaybakac/announceflow/blob/main/services/stream_service.py#L617
[race-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_xrun_auto_restart.py#L546
[group]: https://github.com/berkaybakac/announceflow/blob/main/scripts/usage_report.py#L173
[group-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_usage_report.py#L97
[profile]: https://github.com/berkaybakac/announceflow/blob/main/deploy.sh#L59
[exclude-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_deploy_profiles.py#L15
[migrate]: https://github.com/berkaybakac/announceflow/blob/main/database/__init__.py#L255
[upgrade-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_db_upgrade_from_old_versions.py#L33
