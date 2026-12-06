# lnbackup Specification

This document specifies what `lnbackup` does, and the qualities its design relies on.
It describes behaviour, not how any particular version is written.

## Purpose

`lnbackup` creates point-in-time backups of one or more source trees into a destination directory.
Each backup is a complete, browsable mirror of the sources.
Files that have not changed since the previous backup, and files whose content already exists in the destination, take no extra space.
Older backups are thinned out on a fixed schedule.

## Terms

- **Source**: an absolute path to a file or directory to back up.
- **Destination**: the directory that holds all backups, `DEST`.
- **Backup**: a directory in the destination named after the local date and time its run started, `YYYY-MM-DD-HHMMSS`.
- **Latest**: the most recent complete backup, which the next run compares against.
- **Index**: a content-addressed store of hard links to every regular file in any backup.
- **Entry**: a regular file, directory or symbolic link found under a source.
- **Attributes**: an entry's type, permission bits (including set-user-ID, set-group-ID and sticky), owner, group, modification time in whole seconds, and size.

## Modes

There are two modes.

| Mode | Invocation | Effect |
| --- | --- | --- |
| Backup | `[-q] [-e EXCLUDE_FROM] SRC_FROM DEST` | Create a backup, then prune unless `-q` is given. |
| Prune only | `-p DEST` | Prune, without creating a backup. |

`-h` prints the usage text to standard error and exits successfully.

## Inputs

### Source list, `SRC_FROM`

- A file with one source per line.
- Blank lines are ignored.
- At least one source is required.
- Every source must be an absolute path with no `..` component.
- A source that does not exist is not an error: it contributes no entries.

### Exclude list, `EXCLUDE_FROM`

- A file with one pattern per line, matched literally (no wildcards).
- A pattern ending in `/` is a directory pattern.
  It excludes a directory whose path is the pattern or ends in `/` followed by the pattern, and everything beneath such a path.
- Any other pattern is a file pattern.
  It excludes a non-directory entry whose path is the pattern or ends in `/` followed by the pattern.
- A pattern may contain several path components, such as `cache/tmp/`.
- Patterns apply only to entries that exist in the sources.
  An entry that exists only in Latest is never excluded.

### Destination, `DEST`

- Must be an existing directory.
- A value starting with `-` is treated as a relative path, not as an option.

## Validation

Validation happens before anything is written.
Each failure prints a message to standard error and exits with a non-zero status.

| Condition | Message |
| --- | --- |
| Unknown option, wrong number of arguments, empty argument, or `-p` with `-q` | the usage text |
| `EXCLUDE_FROM` given but missing (in either mode) | `EXCLUDE_FROM not found` |
| `SRC_FROM` missing | `SRC_FROM not found` |
| `DEST` missing or not a directory | `DEST is not a directory` |
| `SRC_FROM` lists no sources | `SRC not specified` |
| A source is not absolute, or contains `..` | `<source> is not absolute` |
| A backup with this run's name already exists | `Backup already exists` |

## Destination layout

| Path in `DEST` | Meaning |
| --- | --- |
| `YYYY-MM-DD-HHMMSS` | A complete backup. |
| `YYYY-MM-DD-HHMMSS.incomplete` | A backup in progress. |
| `YYYY-MM-DD-HHMMSS.deleting` | A backup being pruned. |
| `Latest` | A relative symbolic link to the newest complete backup. |
| `Index/HH/KEY` | A hard link to a backed-up regular file. |

Inside a backup, each source appears at its own absolute path, so `/home/me` is backed up to `DEST/YYYY-MM-DD-HHMMSS/home/me`.

Each index key is `HASH MODE UID GID MTIME SIZE`, separated by single spaces:

- `HASH`: the lowercase hexadecimal SHA-1 of the file's content.
- `MODE`: the four-digit octal permission bits.
- `UID`, `GID`: the numeric owner and group.
- `MTIME`: the modification time in seconds since the epoch.
- `SIZE`: the size in bytes.

`HH` is the first two characters of `HASH`, which spreads the index over at most 256 directories.
Because the key includes the attributes as well as the content, every hard link to an index entry carries the same attributes.

## Backup

### Start

1. The run's name is the current local time as `YYYY-MM-DD-HHMMSS`.
2. If a backup with that name exists, the run fails.
3. `Backup started` is reported.
4. The directory `NAME.incomplete` is created, with the parent directories of each source inside it.
   These parent directories get default attributes, not those of the originals.

### Listing

Two listings are produced, each with one record per entry, holding the entry's attributes, its device and its path.

- **Source listing**: every entry under every source, recursively.
  Symbolic links are listed, not followed.
  Other types, such as named pipes, sockets and device files, are left out.
  Repeated slashes in paths are collapsed.
  Entries that can't be read are reported, and the listing continues.
- **Latest listing**: every entry under Latest, with the Latest prefix removed so that each path matches the source path it was copied from.
  If there is no Latest, this listing is empty.

### Joining

Both listings are sorted by path, using the same ordering, and then merged in a single pass as a full outer join on path.
Each output row pairs the source attributes with the Latest attributes for one path, and either side may be absent.

| Source | Latest | Meaning |
| --- | --- | --- |
| present | absent | New entry. |
| present | present | Entry that may have changed. |
| absent | present | Entry removed from the sources. |

Because a directory's path is a prefix of its children's paths, every directory is processed before anything inside it.

### Processing each row

Rows are processed in path order.

1. If the source entry is excluded, it is skipped.
   `Excluding: <path>` is reported for the first excluded path, but not for paths beneath it.
2. Otherwise, by the source entry's type:

| Source type | Action |
| --- | --- |
| absent | Nothing is created. If Latest had a regular file, it is reported as removed. |
| directory | A directory is created with the source's permission bits, and the source's owner and group if they differ from the running user's. Its modification time is not preserved. |
| symbolic link | The link itself is copied, keeping its target and, where supported, its attributes. |
| regular file | See below. |

When a directory or symbolic link replaces what was a regular file in Latest, the old file is reported as removed.

### Regular files

A regular file is **unmodified** if Latest has a regular file at the same path with the same permission bits, owner, group, modification time and size.
Content is not read to decide this.

- **Unmodified**: the new backup gets a hard link to the file in Latest.
  Nothing is reported.
- **New or modified**:
  1. If Latest had a regular file at that path, it is reported as removed.
  2. The new file is reported as added.
  3. The file's content is hashed and its index key formed.
  4. If the key is in the index, the new backup gets a hard link to the index entry.
     This shares storage with moved, renamed and duplicate files, in any backup or source.
  5. Otherwise the file is copied, keeping its permission bits, owner, group and times.
     The copy shares storage with the source (copy-on-write) where the platform and filesystem allow it, and is a full copy otherwise.
     The copy is then added to the index.

### Change reports

Removed and added regular files are reported to standard error as one tab-separated record each:

```text
SIGN	MODE	UID	GID	MTIME	SIZE	PATH
```

`SIGN` is `-` for the version in Latest and `+` for the version in the new backup.
A modified file therefore produces a `-` record followed by a `+` record.

### Finish

1. If a backup with this run's name now exists, because another run started in the same second, the incomplete backup is removed and the run fails with `Backup already exists`.
2. `NAME.incomplete` is renamed to `NAME`.
3. `Latest` is replaced with a link to `NAME`.
4. `Backup complete` is reported.

### Interruption

On a hang-up, interrupt or termination signal, `Backup interrupted` is reported, the incomplete backup is removed, and the run exits with a non-zero status.
Latest and existing backups are left untouched.

### Per-entry failures

A failure to read, copy, hash or link a single entry is reported and does not stop the backup.
The backup still completes, without that entry.

## Pruning

Pruning runs after a successful backup unless `-q` is given, or on its own with `-p`.

1. The candidates are the directories directly in `DEST` whose names match `YYYY-MM-DD-HHMMSS` exactly.
   Incomplete and deleting backups are never candidates.
2. Each candidate's name is read as a local time.
3. Candidates are grouped by ISO week and by calendar day, and ordered by time within each group.
4. With `DAY_AGO` as now minus one day, and `MONTH_AGO` as now minus one calendar month:

| Backup time | Kept |
| --- | --- |
| after `DAY_AGO` | all |
| after `MONTH_AGO`, up to `DAY_AGO` | the earliest of each calendar day |
| up to `MONTH_AGO` | the earliest of each ISO week |

5. Each backup to remove is reported as `Removing old backup: <name>`, renamed to `<name>.deleting`, then deleted.
6. Index entries that no backup links to any more, those with a link count of one, are deleted.

## Non-functional requirements

### Streaming

- Work flows through a chain of concurrent stages: list, normalise, sort, join, decide, link.
  Each stage consumes the previous stage's output as a stream of records, one per line.
- Apart from sorting, no stage holds a full listing in memory.
  Memory use is independent of the number of entries, except for the sort, which may spill to temporary storage for large trees.
- Sorting is the only stage that must see all of its input before producing output.
  Listing the sources and listing Latest run concurrently.
- Hard links are made by a separate final stage, fed a stream of link requests, so that decisions and linking overlap.
  A link that fails is reported and does not stop the stream.
- An index entry is created as soon as a file is copied, before the link stage catches up, so a duplicate later in the same run finds it.

### Joining instead of lookups

- Comparing the sources with Latest is a merge of two sorted streams, not a lookup per entry.
  The cost is dominated by the two sorts, `O(n log n)`, followed by one linear pass.
- No entry in Latest is examined individually.
  Its attributes come from one recursive listing.
- Both listings must use the same sort order, and paths must be normalised the same way, or matching entries are missed and treated as new and removed.

### Performance

- Unmodified files cost one listing record each, and no content reads.
- Content is read and hashed only for new or modified files.
- Copies use copy-on-write where available, so new files take no extra space until the source changes.
- Faster listing and linking strategies are used when the system offers them, with slower, portable fallbacks.

### Storage efficiency

- Every backup is a full mirror, but an unchanged file is stored once across all backups.
- Content identical to any file already in the index, whether moved, renamed, duplicated or restored, is stored once.
- Pruning removes whole backups, and then any content no remaining backup refers to.

### Safety and consistency

- A backup is only given its final name once it is complete, so a backup without a suffix is always whole.
- Latest is only changed once the new backup is complete, so the next run always compares against a whole backup.
- A backup is renamed before deletion, so one that is partly deleted is never mistaken for a complete one.
- Existing backups are never modified.
  New backups only add hard links to their files.
- Files in different backups that share storage also share attributes.
  Changing the permissions or owner of a file in one backup changes it in every backup that links to it.

### Portability

- Runs on Linux and macOS, and other Unix-like systems with equivalent tools.
- The destination's filesystem must support hard links and symbolic links.
  Backups, Latest and the index must all be on that one filesystem.
- Copy-on-write copies are made where the platform supports them: within one filesystem on macOS, and on any filesystem that supports them on Linux.

### Privileges

- Run as an ordinary user, files are owned by that user, as the platform's copy rules allow.
- Run with enough privilege, owners and groups are preserved.

### Logging

- All messages and change records go to standard error.
- Change records are tab-separated, one per line, so they can be filtered or parsed.

## Limitations

- Paths that contain a tab or a newline are not supported, because those characters separate fields and records.
- Only one backup can start in each second.
- Two runs against the same destination at once are not prevented, beyond refusing a duplicate name.
- Change detection relies on attributes.
  A file whose content changes while its size, modification time and other attributes stay the same is treated as unmodified.
- Directory modification times are not preserved.
- An incomplete backup left by a run that was killed without a signal it could catch, or a `.deleting` backup left by an interrupted prune, is not cleaned up.
- Pruning with `-p` can remove the backup Latest points to, if that backup is not the earliest of its day or week.
  The next run then has no Latest to compare against, and reads and hashes every file, though content already in the index is still not stored again.
- A file linked from very many backups can reach the filesystem's limit on hard links, after which links to it fail and are reported.
