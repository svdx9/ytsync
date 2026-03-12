---
id: TASK-1.2
title: Subscribe / Unsubscribe management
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
Implement commands to manage YouTube channel subscriptions. Users subscribe by channel handle (@channel). Each subscription carries per-channel settings: `keep` (number of videos to retain, 0 = unlimited) and `quality` (video quality preset or `audio-only`). Unsubscribing removes the channel from the sync list and optionally deletes its cached videos.

Subscriptions are stored in the persistent config/state established by TASK-1.1 (Configuration system). This task should reuse the config layer from TASK-1.1 for determining file locations.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Running `ytsync subscribe @channel` adds the channel to the subscription list with default settings
- [ ] #2 Running `ytsync subscribe @channel --keep 10 --quality 720p` stores per-channel keep and quality settings
- [ ] #3 Running `ytsync unsubscribe @channel` removes the channel from the subscription list
- [ ] #4 Running `ytsync unsubscribe @channel --delete-videos` also deletes cached videos for that channel
- [ ] #5 Running `ytsync subscriptions` (or equivalent list command) displays all subscribed channels with their settings
- [ ] #6 Subscribing to an already-subscribed channel updates its settings rather than creating a duplicate
- [ ] #7 Unsubscribing from a channel not in the list produces a clear error message
- [ ] #8 Quality setting accepts standard presets (e.g. 1080p, 720p, 480p, audio-only)
<!-- AC:END -->
