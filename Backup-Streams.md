# 🔁 Backup Streams

Some channels have more than one stream source.

Example:

```text
Channel Name [1]
Channel Name [2] [Backup 1]
Channel Name [3] [Backup 2]
```

Backups are alternative sources for the same channel.

The automatic updater is intentionally backup-oriented. It does not use a display name or stream URL alone as channel identity, helping prevent unrelated foreign feeds from being introduced as backups.
