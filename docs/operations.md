# Operations

## End-to-end ownership in customer stores

For a Pi update, I check that the store’s library and schedules survive the restart. For a Windows release, I check the executable that staff will download. The Pi’s release stamp records the revision, tag, branch and UTC deployment time so I can interpret a support dump against the version that produced it. [Release stamp][stamp] · [Windows release workflow][windows]

## Release engineering

| Deployment profile | When I use it | What the profile does |
| --- | --- | --- |
| `standard` | Development or staging | Syncs the application and installs system dependencies and the service unit by default. |
| `field-update` | An installed store | Excludes media, configuration, logs, runtime data, prayer caches, the database and its SQLite sidecar files. OS package and service-unit changes require an explicit choice. |
| `clean-delivery` | A handoff that calls for clearing content | Empties media, logs and runtime directories and deletes top-level database files. Existing installation settings survive the cleanup. |

I deploy over SSH with rsync. On restart, the service upgrades the preserved database in place. The migration tests load fixtures produced by v1.0.0 and v2.2.0, initialize each twice, compare the resulting schema to a fresh installation and check stored media, schedules, playlist and volume. The deployment probe checks the HTTP health response. The player backend, scheduler state and sound at the intended output have separate checks. [Profile selection][profiles] · [Exclusion test][exclude-test] · [Migrations][migrations] · [Upgrade fixtures][fixtures] · [Health probe][probe]

CI exercises Python 3.11 with the desktop dependencies and Python 3.13 with the Pi dependency set. The Windows release workflow builds the tagged executable and runs its packaged self-test before attaching it to a release. I stage that executable for download from the store’s Settings panel. The self-test catches missing packaged dependencies. Audio capture is a separate hardware check. [CI profiles][ci] · [Packaged self-test][windows] · [Missing-dependency test][self-test]

## Field observability and diagnostics

For a reported interruption, I start with the release stamp, the reported time and the range of logs the dump retains. The incident report puts structured events, application logs and SQLite usage sessions on one UTC timeline. I follow the stream ID across receiver restarts, then compare sender heartbeats, receiver buffer faults and UDP overrun counts around the interruption. An older release can lack a measurement entirely. Its diagnostic report labels that metric unavailable and still surfaces faults it did measure. [Timeline builder][timeline] · [Three-source test][timeline-test] · [Metric coverage][coverage] · [Older-release test][old-test]

At one store, I matched 124 scheduled dispatches to a player start for the same catalogued announcement within ten seconds, from 28 July through the morning of 28 November 2026. The 09:00 announcement on 28 November reached the player one second after dispatch. That measures the handoff to playback. Hearing the announcement finish would require an observation at the speaker.

[Case study](../README.md) · [Design decisions](decisions.md)

[stamp]: https://github.com/berkaybakac/announceflow/blob/main/deploy.sh#L101
[windows]: https://github.com/berkaybakac/announceflow/blob/main/.github/workflows/release-windows-agent.yml#L53
[profiles]: https://github.com/berkaybakac/announceflow/blob/main/deploy.sh#L59
[exclude-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_deploy_profiles.py#L15
[migrations]: https://github.com/berkaybakac/announceflow/blob/main/database/__init__.py#L255
[fixtures]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_db_upgrade_from_old_versions.py#L33
[probe]: https://github.com/berkaybakac/announceflow/blob/main/deploy.sh#L301
[ci]: https://github.com/berkaybakac/announceflow/blob/main/.github/workflows/test.yml#L14
[self-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_agent_self_test.py#L54
[timeline]: https://github.com/berkaybakac/announceflow/blob/main/scripts/incident_report.py#L137
[timeline-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_incident_report.py#L134
[coverage]: https://github.com/berkaybakac/announceflow/blob/main/diagnose.py#L242
[old-test]: https://github.com/berkaybakac/announceflow/blob/main/tests/test_diagnose_unsupported_metrics.py#L126
