+++
title = "[journald] How rotation works?"
date = 2026-12-23
[taxonomies]
tags= ["journald"]
+++

# There are 2 storages for journals

```shell
lab:~$ man 5 journald.conf |
> grep -A1 "Storage=$" |
> tr -s ' '
 Storage=
 Controls where to store journal data. One of "volatile", "persistent", "auto" and "none". If "volatile",
```

There are 2 places where `journald` stores journals by default:
- volatile (i.e. runtime, `tmpfs`, `/run/systemd/journal`)
- persistent (i.e. system, `/var/log/journal`)

# What options do we have?

## Both types of storage have a set of duplicate options
- `(System\|Runtime)MaxUse`
    - how much space all journals may use up at most
    - default: 10% of the respective file system but capped at 4G
    - *N.B.*: as only archived (that is not active) journal files are deleted, there might be more space used.
- `(System\|Runtime)KeepFree`
    - how much space shall be left free
    - default: 5% of the respective file system but capped at 4G
    - *N.B.*: when it's violated, `journald` won't reactively delete archived journals (except when vacuuming) but rather stop using more space (and decrease this threshold to the actual size of the free space in case it's the startup of `journald`).
- `(System\|Runtime)MaxFiles`
    - how many journal files to keep at most
    - default: 100
    - *N.B.*: as only archived (that is not active) journal files are deleted, there might be more journal files.
- `(System\|Runtime)MaxFileSize`
    - how much disk space each individual journal may use up at most
    - default: 1/8th of the respective `(System\|Runtime)MaxUse`
        - capped at 128M (or 4G if journal compact mode is enabled)
    - *N.B.*: compared with `rsyslog` and `logrotate` integration, `journald` doesn't require an explicit rotation step triggered by a timer, it checks the size limit on each extension.

We can see these numbers on my lab machine:<br>
```shell
lab:~$ journalctl -b -u systemd-journald.service -o cat |
> grep -iE 'journal .* is|max' |
> sed -E 's/604[[:alnum:]]+/JOURNAL_ID/g'
Runtime Journal (/run/log/journal/JOURNAL_ID) is 4.8M, max 39.1M, 34.2M free.
System Journal (/var/log/journal/JOURNAL_ID) is 70.1M, max 1.8G, 1.7G free.
lab:~$ journalctl --disk-usage
Archived and active journals take up 77.8M in the file system.
lab:~$ df -h /{var,run}/log/journal/
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda1        19G  2.7G   16G  15% /
tmpfs           392M  1.1M  391M   1% /run
lab:~$ echo "19 * 0.1" | bc
1.9
lab:~$ echo "0.392 * 0.1" | bc
.039
```

## And then there are per-file options
- `MaxFileSec`
    - the maximum time to store new entries in a single journal file before rotating to the next one
    - default: `1 month`
- `MaxRetentionSec`
    - the maximum time to store journal entries
    - default: 0 (the feature is turned off)
    - *N.B.*: it means that if an archived journal has at least one entry older than the specified time span, it will be deleted. If we set both `MaxFileSec` and `MaxRetentionSec` to `1month` we can lose all our logs for the month at once.

# What events trigger vacuuming?

- Explicit vacuuming
    - ```shell
      lab:~$ journalctl --help | grep vacuum
         --vacuum-size=BYTES     Reduce disk usage below specified size
         --vacuum-files=INT      Leave only the specified number of journal files
         --vacuum-time=TIME      Remove journal files older than specified time
      ```
- Rotation of an active journal file
    - either explicitly requested: `journalctl --rotate`
    - or triggered by `MaxFileSec`/`MaxFileSize` violation
    - or triggered by `ENOSPC`, `EDQUOT` on an extension attempt
- Flushing of the runtime logs to the persistent storage
    - either explicitly requested: `journalctl --flush`
    - or triggered by `systemd-journal-flush.service` on boot to persist early boot logs
- Relinquishing of the logs back to the volatile storage
    - explicitly requested: `journalctl --relinquish-var/--smart-relinquish-var`

# Are archived journals immutable?

`journald` treats already archived journals as an immutable history. For example, it won't chunk archived journals just to satisfy new lesser value of `SystemMaxFileSize`.

As another example, if we change `SystemMaxFileSize=1G` to `SystemMaxFileSize=512M` and reload `journald` while having one active journal of size, say, `984M`, the next time `journald` tries to extend this journal it will rotate it and archive the oversized file as-is.

# References
- `man 5 journald.conf` [web version from man7.org](https://man7.org/linux/man-pages/man5/journald.conf.5.html).
