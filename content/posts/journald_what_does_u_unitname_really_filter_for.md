+++
title = "[journald] What does `-u unitname` really filter for?"
date = 2026-12-21
[taxonomies]
tags= ["journald"]
+++

```shell
lab@ubuntu-server:~$ export SYSTEMD_LOG_LEVEL=debug
lab@ubuntu-server:~$ journalctl -u ssh.service -n 0 2>&1 |
> grep -i filter
Journal filter: ((OBJECT_SYSTEMD_UNIT=ssh.service AND _UID=0) OR (UNIT=ssh.service AND _PID=1) OR (COREDUMP_UNIT=ssh.service AND _UID=0 AND MESSAGE_ID=fc2e22bc6ee647b6b90729ab34a250b1) OR _SYSTEMD_UNIT=ssh.service)
```

With word-wrapping:
> Journal filter: ((OBJECT_SYSTEMD_UNIT=ssh.service AND _UID=0) OR (UNIT=ssh.service AND _PID=1) OR (COREDUMP_UNIT=ssh.service AND _UID=0 AND MESSAGE_ID=fc2e22bc6ee647b6b90729ab34a250b1) OR _SYSTEMD_UNIT=ssh.service)

It was expected but what is the template for this<br> `MESSAGE_ID=fc2e22bc6ee647b6b90729ab34a250b1`?

```shell
lab@ubuntu-server:~$ grep -A10 "fc2e22bc6ee647b6b90729ab34a250b1" /lib/systemd/catalog/systemd.catalog
-- fc2e22bc6ee647b6b90729ab34a250b1
Subject: Process @COREDUMP_PID@ (@COREDUMP_COMM@) dumped core
Defined-By: systemd
Support: http://www.ubuntu.com/support
Documentation: man:core(5)

Process @COREDUMP_PID@ (@COREDUMP_COMM@) crashed and dumped core.

This usually indicates a programming error in the crashing program and
should be reported to its vendor as a bug.
```

Makes sense! And, actually, instead of grepping over `/lib/systemd/catalog`, there's an option just for that:

```shell
lab@ubuntu-server:~$ journalctl --dump-catalog fc2e22bc6ee647b6b90729ab34a250b1
Successfully forked off '(pager)' as PID 2715.
Skipping PR_SET_MM, as we don't have privileges.
Found cgroup2 on /sys/fs/cgroup/, full unified hierarchy
Pager executable is "pager", options "FRSXMK", quit_on_interrupt: yes
-- fc2e22bc6ee647b6b90729ab34a250b1
Subject: Process @COREDUMP_PID@ (@COREDUMP_COMM@) dumped core
Defined-By: systemd
Support: http://www.ubuntu.com/support
Documentation: man:core(5)

Process @COREDUMP_PID@ (@COREDUMP_COMM@) crashed and dumped core.

This usually indicates a programming error in the crashing program and
should be reported to its vendor as a bug.
```

# Bonus

Other peculiar filter-shortcuts:

```shell
lab@ubuntu-server:~$ export SYSTEMD_LOG_LEVEL=debug
lab@ubuntu-server:~$ # -t
lab@ubuntu-server:~$ journalctl -t my_id -n 0 2>&1 | grep -i filter
Journal filter: SYSLOG_IDENTIFIER=my_id
lab@ubuntu-server:~$ # -p
lab@ubuntu-server:~$ journalctl -p err -n 0 2>&1 | grep -i filter
Journal filter: (PRIORITY=3 OR PRIORITY=2 OR PRIORITY=1 OR PRIORITY=0)
lab@ubuntu-server:~$ journalctl -p err..notice -n 0 2>&1 | grep -i filter
Journal filter: (PRIORITY=5 OR PRIORITY=4 OR PRIORITY=3)
lab@ubuntu-server:~$ # -b
lab@ubuntu-server:~$ journalctl -b -n 0 2>&1 | grep -i filter
Journal filter: _BOOT_ID=6fb09577e60441a5a2575f67ba0c5ad0
lab@ubuntu-server:~$ # -k
lab@ubuntu-server:~$ journalctl -k -n 0 2>&1 | grep -i filter
Journal filter: (_TRANSPORT=kernel AND _BOOT_ID=6fb09577e60441a5a2575f67ba0c5ad0)
```
