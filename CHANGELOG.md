# Changelog

All notable changes to lnbackup are listed here, newest first.

## Unreleased

## 1.7.0 - 2026-12-07

### Changed

- File listing works with BusyBox `find` and `stat`, and with GNU `stat` without GNU `find`, and pruning works with BusyBox `date`, so `lnbackup` runs on Alpine with only `coreutils` added, for `join`. There, a month before is 31 days before, so pruning never removes a backup that GNU or BSD `date` would keep.

### Fixed

- BusyBox `date` is no longer mistaken for GNU `date`. Pruning used to fail with `date: invalid date '-1day'`.
- Without a supported `find` or `stat`, `sha1sum` or `shasum`, or `date`, `lnbackup` stops before it starts with `No supported find or stat found`, `No sha1sum or shasum found` or `No supported date found`. It used to try BSD `stat`, `shasum` or BSD `date` anyway, and fail with their errors.

## 1.6.0 - 2026-12-07

### Added

- `make install` installs the tool and its man page, and `make uninstall` removes them. Set `PREFIX` to install somewhere other than `/usr/local`.

### Changed

- A file that can't be backed up is reported with `SRC not backed up`, and the backup carries on.

### Fixed

- A failing step, such as `sort` or `join`, now fails the backup with `Backup failed`, and removes the incomplete backup. It used to say `Backup complete` and make the incomplete backup `Latest`.

## 1.5.2 - 2026-12-02

### Added

- A `lnbackup.1` man page.

### Changed

- The usage text shows the script's name, not its full path.
- `DEST` must be a directory, `DEST is not a directory`, with or without `-p`.
- A `DEST` that starts with `-` is accepted.

### Fixed

- On macOS, new backup files are created as clonefile copies again. Since 1.5.1, they were copied in full.
- A missing `SRC_FROM` or `EXCLUDE_FROM` is now an error, `SRC_FROM not found` or `EXCLUDE_FROM not found`. A missing `SRC_FROM` used to be reported as `SRC not specified`, and a missing `EXCLUDE_FROM` was ignored.
- `-p` checks that `DEST` exists.

## 1.5.1 - 2026-11-12

No user-visible changes.

## 1.5.0 - 2026-03-29

### Added

- `-e EXCLUDE_FROM` excludes the files and directories listed in a file.
- `-p` only prunes the destination directory.
- `-q` skips pruning.

## 1.4.0 - 2025-03-16

### Added

- GNU `find` installed as `gfind` is used when `perl` isn't available.

### Changed

- Each changed file is reported as tab-separated records, `-` for the old version and `+` for the new one, with the mode, user, group, modification time and size.
- An old backup is renamed with `.deleting` before it is removed, so a partly removed backup is never mistaken for a complete one.

## 1.3.0 - 2022-12-19

### Fixed

- Empty arguments are now rejected.

## 1.2.0 - 2021-05-15

### Added

- Files that were removed from the source are reported.

## 1.1.2 - 2021-05-15

### Added

- Files that can't be read are reported.

## 1.1.1 - 2017-11-06

### Fixed

- A backup that already exists is never overwritten, including one that started in the same second.
- Pruning works when there is no `Index` directory yet.

## 1.1 - 2017-11-04

### Added

- On Linux, new backup files are created as reflink copies where the filesystem supports them.

## 1 - 2017-10-14

### Added

- First release.
