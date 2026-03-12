# ytsync — Product Requirements Document

## Overview

`ytsync` is a CLI tool for maintaining a local cache of YouTube videos for offline viewing. It syncs a configured set of subscribed channels on demand.

## Features

### Configuration

- Set the local cache directory via a config command.
- Config persisted between invocations.

### Subscribe / Unsubscribe

- Subscribe to a YouTube channel by handle (`@channel`).
- Per-channel settings:
  - `keep` — number of videos to retain locally (`0` = unlimited)
  - `quality` — video quality or `audio-only`
- Unsubscribe removes the channel from sync; optionally deletes its cached videos.

### Sync

- Checks each subscribed channel for new videos.
- Downloads new videos not already in the cache.
- Removes oldest cached videos exceeding the channel's `keep` limit.
- `--dry-run` flag: prints planned actions without executing them.

### Persistent Store

- Tracks download history across invocations.
- Each entry stores a hash of the file content (filename-independent).
- Used to avoid re-downloading and to manage retention.

## Out of Scope

- Playlist support
- Authentication / private videos
- GUI or web interface
