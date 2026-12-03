# lnbackup

`lnbackup` is a backup program capable of creating backup directories that mirror the source without duplicating unmodified files.

Each run results in a new backup directory named with the date and time the backup started.
Each backup directory is a complete mirror of the source.
Unmodified backup files are hard linked.
New backup files are created as copy-on-write duplicates of source files if possible.
Files are also indexed by hash to identify moved, renamed, and duplicate files.
Unless `-q` is given, older backups are pruned: after a day, one is kept for each day, and after a month, one for each week.

## Website

https://paulbeard.name

## Requirements

- bash 3.2 or later
- `sha1sum` or `shasum`
- Optionally, `perl`, for faster file listing and linking
- Optionally, GNU `find` (`gfind`), for faster file listing without `perl`

## Install

Install the tool, and its man page:

```bash
sudo install lnbackup /usr/local/bin/
sudo install -d /usr/local/share/man/man1/
sudo install -m 644 lnbackup.1 /usr/local/share/man/man1/
```

Then `man lnbackup` shows the manual.

## Help

```text
$ lnbackup -h
lnbackup version 1.5.2
Copyright (c) 2026 Paul Beard.
Website: paulbeard.name

lnbackup is a backup program capable of creating backup directories that mirror the source without duplicating unmodified files.

Usage: lnbackup [-h] [-q] [-e EXCLUDE_FROM] SRC_FROM DEST
       lnbackup [-h] -p DEST

Options:
 -h              show this help
 -p              only prune   the destination directory
 -q              skip pruning the destination directory
 -e EXCLUDE_FROM read exclude list from file
 SRC_FROM        read source  list from file
 DEST            destination directory
```

## Files

In `DEST`:

- `YYYY-MM-DD-HHMMSS`: a backup
- `Latest`: a symbolic link to the newest backup
- `Index`: hard links to backed-up files, named by hash and attributes
- `YYYY-MM-DD-HHMMSS.incomplete`: a backup in progress
- `YYYY-MM-DD-HHMMSS.deleting`: a backup being pruned

## Limitations

- Each source in `SRC_FROM` must be an absolute path.
- File names that contain a tab or a newline are not supported.
- Only one backup can start each second.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Test

```bash
./test
```

The tests run `./lint` and then the tests on this machine, and again in a Debian container when Podman, Docker or the macOS `container` tool is running.

## Licence

BSD 2-Clause licence. See [LICENSE](LICENSE).
