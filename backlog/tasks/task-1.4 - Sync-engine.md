---
id: TASK-1.4
title: Sync engine
status: To Do
assignee: []
created_date: '2026-03-12 15:53'
labels: []
dependencies:
  - TASK-1.1
  - TASK-1.2
  - TASK-1.3
references:
  - PRD.md
parent_task_id: TASK-1
priority: high
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Implement the core sync command that ties everything together. For each subscribed channel, the sync engine:

1. Fetches the channel's recent video list (using yt-dlp or the YouTube API).
2. Compares against the persistent download history (TASK-1.3) to identify new videos.
3. Downloads new videos to the cache directory (TASK-1.1 config) at the channel's configured quality (TASK-1.2 subscriptions).
4. Records each download in the persistent store with a content hash.
5. Enforces the channel's `keep` limit by removing the oldest cached videos that exceed it.

Must support a `--dry-run` flag that prints planned actions (downloads and deletions) without executing them.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Running `ytsync sync` downloads new videos for all subscribed channels
- [ ] #2 Videos are saved to the configured cache directory in per-channel subdirectories
- [ ] #3 Videos already present in the download history (by video ID) are not re-downloaded
- [ ] #4 Each downloaded video is recorded in the persistent store with its content hash
- [ ] #5 Videos are downloaded at the quality configured for each channel
- [ ] #6 When a channel's cached video count exceeds its `keep` setting, the oldest videos are deleted and their store records removed
- [ ] #7 A channel with `keep=0` (unlimited) never has videos pruned
- [ ] #8 Running `ytsync sync --dry-run` prints planned downloads and deletions without performing them
- [ ] #9 Sync reports progress: which channel is being checked, what is being downloaded/deleted
- [ ] #10 Sync handles network errors gracefully (reports failure for a channel and continues with the next)
<!-- AC:END -->
