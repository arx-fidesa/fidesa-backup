# Fidesa Backup

Fidesa Backup is a Windows desktop application for backing up folders to a local or network-mounted directory. It stores each backup as a snapshot with a searchable catalog, so you can browse past backups, restore files, and check that the stored data is still intact.

![Fidesa Backup main window](docs/images/main-window.png)

The project is under active development. File formats are not yet stable (see [Project status](#project-status)).

## Key features

- **Full and incremental backups.** The default mode is incremental when a previous snapshot exists, and full otherwise. A full backup can be forced. Unchanged files, detected by path, size and modification time, are not copied again.
- **Snapshot history.** Every backup is a snapshot with a complete catalog of directories and files, including sizes, SHA-256 checksums and metadata.
- **Restore.** Restore a whole source, a directory, or a single file from any snapshot. The data is checked against its checksum during restore.
- **Verification.** Run a full verification, which reads all stored files, or a quick check for missing files and wrong sizes.
- **Optional encryption.** Repositories can be encrypted with a master key. The key is derived with Argon2id, and the data is encrypted with XChaCha20-Poly1305 (libsodium). Encryption is chosen when the repository is created and cannot be changed later.
- **Compression.** Optional zstd compression, applied before encryption.
- **Snapshot deletion.** Delete a single snapshot. Files that other snapshots still use are kept.
- **Crash safety.** Backups run in a transaction with a repository lock, and an interrupted backup is cleaned up or rolled back on the next run.
- **Progress and cancellation.** The GUI shows progress for backup, restore and verification, and each can be cancelled.
- **GUI and CLI.** A Qt desktop application and a command-line tool (`backup`, `list`, `restore`, `verify`, `delete`).

## Editions

The repository contains the **Free** application (`src/apps/free`) and a command-line tool (`src/apps/cli`). Planned Pro features are described in the internal notes in [docs/](docs/). Examples are scheduling, retention, multiple profiles, network protocols and restic integration. None of these are implemented.

## Limitations

- Sources and destinations are local file system paths only. Network shares work only if they are mounted as a path.
- Backups are started manually. There is no scheduler, automatic retention or pruning.
- Single-file restore is available in the GUI only if the repository supports it. The CLI also restores by IDs obtained with `list`.
- Matching file contents in unrelated files are not deduplicated.
- A compressed repository cannot be read directly from disk.

## Technology

- C++ with Qt 6 (Widgets, SQL/SQLite)
- SQLCipher, libsodium, zstd (via vcpkg)
- MSBuild / Visual Studio solution: [src/FidesaBackup.slnx](src/FidesaBackup.slnx)

## Requirements

Windows, x64. The project files target the MSVC v143 toolset, Windows SDK 10.0 and Qt 6.12.0 (`msvc2022_64`). No binary releases are published in this repository.

## Building

See [docs/build.md](docs/build.md) for build instructions.

## Project status

Pre-release. The catalog schema is still in development, and older development repositories may need to be recreated when the layout changes. Do not rely on it as the only copy of important data.

## Documentation

- [Backup catalog and recovery](docs/backup-catalog.md)
- [Build instructions](docs/build.md)

## License

Copyright (c) 2026 Fidesa. All rights reserved. Fidesa Backup is proprietary software; see [LICENSE](LICENSE). No permission to use, copy, modify or distribute it is granted without prior written permission from the copyright holder.
