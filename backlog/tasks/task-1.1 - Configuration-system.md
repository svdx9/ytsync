---
id: TASK-1.1
title: Configuration system
status: To Do
assignee: []
created_date: '2026-03-12 15:52'
labels: []
dependencies: []
references:
  - PRD.md
parent_task_id: TASK-1
priority: high
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Implement the CLI scaffolding and configuration subsystem for ytsync. This is the foundation all other features build on.

The tool needs a `config` command that lets users set the local cache directory. Configuration must be persisted to disk between invocations (e.g. a JSON or TOML file in an XDG-compliant location). The CLI entrypoint and argument parsing framework should also be established here so subsequent tasks can add subcommands.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Running `ytsync config set cache-dir /path/to/dir` persists the cache directory to a config file
- [ ] #2 Running `ytsync config get cache-dir` prints the current cache directory
- [ ] #3 Config file is created automatically on first write if it does not exist
- [ ] #4 Config persists across process invocations (exit and re-run reads same values)
- [ ] #5 Invalid or missing cache directory path is rejected with a clear error message
- [ ] #6 CLI entrypoint is established with a help flag (`--help`) that lists available subcommands
<!-- AC:END -->
