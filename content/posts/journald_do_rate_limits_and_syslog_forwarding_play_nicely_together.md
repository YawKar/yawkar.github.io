+++
title = "[journald] Do rate limits and syslog forwarding play nicely together?"
date = 2026-12-25
[taxonomies]
tags= ["journald"]
+++

Forwarding is enabled and running:<br>
```shell
lab:~$ systemd-analyze cat-config systemd/journald.conf |
> grep "^Forward"
ForwardToSyslog=yes
lab:~$ sudo lsof /run/systemd/journal/syslog
COMMAND  PID   USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
systemd    1   root   37u  unix 0xffff8e3a45f2a000      0t0 2505 /run/systemd/journal/syslog type=DGRAM (UNCONNECTED)
rsyslogd 740 syslog    3u  unix 0xffff8e3a45f2a000      0t0 2505 /run/systemd/journal/syslog type=DGRAM (UNCONNECTED)
lab:~$ sudo lsof /var/log/syslog
COMMAND  PID   USER   FD   TYPE DEVICE SIZE/OFF  NODE NAME
rsyslogd 740 syslog    7w   REG  253,1  1944656 13949 /var/log/syslog
```

The experiment:<br>
```shell
lab:~$ sudo systemd-run -u fwd \
> -p LogRateLimitIntervalSec=30 \
> -p LogRateLimitBurst=10 \
> -- bash -c 'seq 1000 | sed s/^/fwd_/; sleep 2'
Running as unit: fwd.service; invocation ID: 490839456a7f4452b43f92269e32eed4
lab:~$ sleep 4
jolab:~$ journalctl -u fwd.service -o cat | grep -c "^fwd_"
35
lab:~$ sudo grep -c " fwd_" /var/log/syslog
1000
```

# Resolution

Not at all. `[Log]RateLimit*` shields `journald` journals only.

# References
- `man 5 journald.conf` [web version from man7.org](https://man7.org/linux/man-pages/man5/journald.conf.5.html).
- `man 5 systemd.exec` [web version from man7.org](https://man7.org/linux/man-pages/man5/systemd.exec.5.html).
- [This blog: `[journald]: How rate limiters work?`](../journald_how_rate_limiters_work).
