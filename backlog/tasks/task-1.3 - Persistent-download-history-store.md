---
id: TASK-1.3
title: Persistent download history store
status: To Do
assignee: []
created_date: '2026-03-12 15:53'
labels: []
dependencies:
  - TASK-1.1
references:
  - PRD.md
parent_task_id: TASK-1
priority: high
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Implement a persistent store that tracks which videos have been downloaded across invocations. Each entry records a content hash of the downloaded file (filename-independent) so the sync engine can avoid re-downloading videos and manage retention correctly.

This store is used by the sync task (TASK-1.3) to decide what to download and what to prune. It should be stored within or alongside the cache directory configured in TASK-1.1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Store persists download records across process invocations
- [ ] #2 Each record includes: channel handle, video ID, content hash (e.g. SHA-256 of file bytes), download timestamp, and file path
- [ ] #3 Store supports adding a new record when a video is downloaded
- [ ] #4 Store supports querying all records for a given channel
- [ ] #5 Store supports removing a record (for retention cleanup)
- [ ] #6 Content hash is computed from file content, not filename, so renamed files are still recognized
- [ ] #7 Store handles concurrent read/write safely (e.g. file locking or atomic writes)
- [ ] #8 Corrupted or missing store file is handled gracefully with a clear error message
<!-- AC:END -->
