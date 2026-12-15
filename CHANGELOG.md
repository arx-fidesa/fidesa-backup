# Changelog

All notable changes to Fidesa Backup are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/).

## [0.1.0.0] - 2026-12-15

### Added
- Added a desktop backup workflow for choosing source and destination folders, monitoring progress, cancelling jobs, and reviewing backup history.
- Added full and incremental backups with searchable snapshots; incremental backups reuse unchanged files when possible.
- Added restore of complete sources, directories, and individual files from snapshots.
- Added quick and full verification of stored backups.
- Added optional repository encryption and Zstandard compression.
- Added snapshot deletion while retaining files still used by other snapshots.
- Added Windows tray controls, optional start-at-login and minimized startup, and backup completion notifications.
- Added an About dialog with application and third-party license information.
