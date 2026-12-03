# Operations

## End-to-end ownership in customer stores

For a Pi update, I check that the store’s library and schedules survive the restart. For Windows, I defined checks on the packaged agent. The Pi’s release stamp records the revision, tag, branch and UTC deployment time so I can compare the intended release with the service boot record. [Release stamp][stamp] · [Windows release workflow][windows]

## Release engineering

| Deployment profile | When I use it | What the profile does |
| --- | --- | --- |
| `standard` | Development or staging | Syncs the application and installs system dependencies and the service unit by default. |
| `field-update` | An installed store | Preserves standard media, settings, the log and runtime directories, timetable caches and SQLite files with their sidecars. Leave both install flags unset to reuse the installed packages and unit. |
| `clean-delivery` | A handoff that calls for clearing content | After syncing application files, stops the service before clearing the designated content paths, databases and caches. Before reassignment, handle surviving settings, credentials, top-level application logs and relocated media separately. |

I deploy over SSH and rsync. Startup upgrades the preserved database in place. Tests initialize v1.0.0 and v2.2.0 fixtures twice, compare tables and columns with a fresh install and verify media, schedules, playlist and saved volume. The v1.0.0 fixture retains volume 37 and seeds unmute at 80. The probe requires HTTP health and a running scheduler when the release reports its state. I check speaker output separately. [Field-update exclusions][profiles] · [Exclusion test][exclude-test] · [Migrations][migrations] · [Upgrade fixtures][fixtures] · [Health probe][probe]

Ubuntu CI defines Python 3.11 desktop and 3.13 Pi dependency profiles. Windows CI builds the EXE and imports a defined set of modules in its packaged self-test. The gate checks the exit code and report. Approved builds can be staged in Settings. Audio capture requires a separate hardware check. [CI profiles][ci] · [Packaged self-test][windows] · [Missing-dependency test][self-test]

## Field observability and diagnostics

I use the release stamp and log window to reconstruct interruptions. The incident report joins events, application logs and SQLite sessions on one UTC timeline. The stream ID connects sender heartbeats, receiver restarts, buffer faults and UDP overruns. Older dumps mark unavailable metrics while retaining observed faults. [Timeline builder][timeline] · [Three-source test][timeline-test] · [Metric coverage][coverage] · [Older-release test][old-test]

From 28 July through the morning of 28 November 2026 at one store, 124 catalogued scheduled dispatches had a player-start entry containing the announcement filename in the next 64 log lines and within ten seconds. A player entry could match more than one dispatch. On 28 November, the 09:00 dispatch and player-start entries appeared at 09:00:02 and 09:00:03 local time, respectively.

[Case study](../README.md) · [Design decisions](decisions.md)

[stamp]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/deploy.sh#L110
[windows]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/.github/workflows/release-windows-agent.yml#L53
[profiles]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/deploy.sh#L63
[exclude-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_deploy_profiles.py#L15
[migrations]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/database/__init__.py#L257
[fixtures]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_db_upgrade_from_old_versions.py#L33
[probe]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/deploy.sh#L319
[ci]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/.github/workflows/test.yml#L14
[self-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_agent_self_test.py#L54
[timeline]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/scripts/incident_report.py#L137
[timeline-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_incident_report.py#L134
[coverage]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/diagnose.py#L242
[old-test]: https://github.com/berkaybakac/announceflow/blob/8128d7981ced56a96ad95a8e2048f84867d5428b/tests/test_diagnose_unsupported_metrics.py#L126
