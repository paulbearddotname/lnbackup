# lnbackup

lnbackup is a backup program capable of creating backup directories that mirror the source without duplicating unmodified files.

Each run results in a new backup directory named with the date and time the backup started.
Each backup directory is a complete mirror of the source.
Unmodified backup files are hard linked.
New backup files are created as copy-on-write duplicates of source files if possible.
Files are also indexed by hash to identify moved, renamed, and duplicate files.

## Website

https://paulbeard.name

## Install

    sudo install lnbackup /usr/local/bin/

## Help

    $ lnbackup -h
    lnbackup version 1.5.0
    Copyright (c) 2026 Paul Beard.
    Website: paulbeard.name

    lnbackup is a backup program capable of creating backup directories that mirror the source without duplicating unmodified files.

    Usage: /usr/local/bin/lnbackup [-h] [-q] [-e EXCLUDE_FROM] SRC_FROM DEST
           /usr/local/bin/lnbackup [-h] -p DEST

    Options:
    -h              show this help
    -p              only prune   the destination directory
    -q              skip pruning the destination directory
    -e EXCLUDE_FROM read exclude list from file
    SRC_FROM        read source  list from file
    DEST            destination directory
