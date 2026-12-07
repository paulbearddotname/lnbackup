# lnbackup

`lnbackup` is a backup program capable of creating backup directories that mirror the source without duplicating unmodified files.

Each run results in a new backup directory named with the date and time the backup started.
Each backup directory is a complete mirror of the source.
Unmodified backup files are hard linked.
New backup files are created as copy-on-write duplicates of source files if possible.
Files are also indexed by hash to identify moved, renamed, and duplicate files.
Unless `-q` is given, older backups are pruned: after a day, one is kept for each day, and after a month, one for each week.

![lnbackup: each backup is a full mirror, and unchanged files are hard linked to one copy](lnbackup.svg)

## Website

https://paulbeard.name

## Requirements

- bash 3.2 or later
- `sha1sum` or `shasum`
- On Alpine, the `coreutils` package, for `join`
- Optionally, `perl`, for faster file listing and linking. File listing also needs `File::Find`: the `perl` package on Debian and Ubuntu, `perl-File-Find` on Fedora
- Optionally, GNU `find` (`gfind`), for faster file listing without `perl`

## Install

Install the tool, and its man page:

```bash
sudo make install
```

Then `man lnbackup` shows the manual.
To install somewhere other than `/usr/local`, set `PREFIX`: `make install PREFIX="${HOME:?}/.local"`.
To remove the tool and its man page, run `sudo make uninstall`.

## Help

```text
$ lnbackup -h
lnbackup version 1.7.0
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

## Security

See [SECURITY.md](SECURITY.md) to report a security problem.

## Test

```bash
./test
```

The tests run `./lint` and then the tests on this machine, and again in Debian, Ubuntu, Fedora and Alpine containers when Podman, Docker or the macOS `container` tool is running. In Alpine they run twice: with GNU `find` and `perl` installed, and with only BusyBox's own commands, apart from `join`. Each test also runs with `perl`, GNU `find` and copy-on-write copies turned off.

## Licence

BSD 2-Clause licence. See [LICENSE](LICENSE).
