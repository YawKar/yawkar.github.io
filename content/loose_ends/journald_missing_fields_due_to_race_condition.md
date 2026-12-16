+++
title = "[🧵][journald] Missing fields due to TOCTOU race condition"
date = 2026-12-16
[taxonomies]
tags= ["loose_ends", "journald", "race_condition"]
+++

There is a **Time-of-Check to Time-of-Use**[^cwe] type of race condition in how `journald` enriches entries with senders' metadata.

Process can already be dead when `journald` tries to get its metadata from `/proc/_PID/*`.

# Example

I'll use the `_COMM` field that gets its value from `/proc/_PID/comm`.

```shell
lab@ubuntu-server:~$ man systemd.journal-fields |
> grep "_COMM=, _EXE=, _CMDLINE=$" -A 1 |
> tr -s ' '
 _COMM=, _EXE=, _CMDLINE=
 The name, the executable path, and the command line of the process the journal entry
```

To trigger the race condition we can try to spam logs from short-living logger processes.

```shell
lab@ubuntu-server:~$ for i in $(seq 1000); do
> logger -t very_fast_logs "iter: $i"
> done
lab@ubuntu-server:~$ journalctl -t very_fast_logs -o json |
> jq -r '._COMM // "missing"' |
> sort |
> uniq -c
    999 logger
      1 missing
```

And we got it! Let's look at the difference between two entries.

```shell
lab@ubuntu-server:~$ journalctl -t very_fast_logs -o json |
> jq -S 'select(has("_COMM") | not)' > raced_entry.json
lab@ubuntu-server:~$ cat raced_entry.json
{
  "MESSAGE": "iter: 455",
  "PRIORITY": "5",
  "SYSLOG_FACILITY": "1",
  "SYSLOG_IDENTIFIER": "very_fast_logs",
  "SYSLOG_TIMESTAMP": "Dec 16 12:20:44 ",
  "_BOOT_ID": "40d85a243eef41ad8bc139adc4b69d1a",
  "_GID": "1000",
  "_HOSTNAME": "ubuntu-server",
  "_MACHINE_ID": "60486b2cf8084d4abc00dfcb1f99ffa6",
  "_PID": "1695",
  "_RUNTIME_SCOPE": "system",
  "_SOURCE_REALTIME_TIMESTAMP": "1797423644190327",
  "_TRANSPORT": "syslog",
  "_UID": "1000",
  "__CURSOR": "s=a76fdfc1ffdf4a20840b5020b412ddf1;i=625b;b=40d85a243eef41ad8bc139adc4b69d1a;m=df6e853;t=662bf4dd2a6db;x=6062b58d91642c9e",
  "__MONOTONIC_TIMESTAMP": "234285139",
  "__REALTIME_TIMESTAMP": "1797423644190427",
  "__SEQNUM": "25179",
  "__SEQNUM_ID": "a76fdfc1ffdf4a20840b5020b412ddf1"
}
lab@ubuntu-server:~$ journalctl -t very_fast_logs -o json -n 1 -r |
> jq -S > full_entry.json
lab@ubuntu-server:~$ cat full_entry.json
{
  "MESSAGE": "iter: 1000",
  "PRIORITY": "5",
  "SYSLOG_FACILITY": "1",
  "SYSLOG_IDENTIFIER": "very_fast_logs",
  "SYSLOG_TIMESTAMP": "Dec 16 12:20:44 ",
  "_AUDIT_LOGINUID": "1000",
  "_AUDIT_SESSION": "2",
  "_BOOT_ID": "40d85a243eef41ad8bc139adc4b69d1a",
  "_CAP_EFFECTIVE": "0",
  "_COMM": "logger",
  "_GID": "1000",
  "_HOSTNAME": "ubuntu-server",
  "_MACHINE_ID": "60486b2cf8084d4abc00dfcb1f99ffa6",
  "_PID": "2240",
  "_RUNTIME_SCOPE": "system",
  "_SELINUX_CONTEXT": "unconfined\n",
  "_SOURCE_REALTIME_TIMESTAMP": "1797423644826983",
  "_SYSTEMD_CGROUP": "/user.slice/user-1000.slice/session-2.scope",
  "_SYSTEMD_INVOCATION_ID": "ea489868f00c422f8980cb9f05b34411",
  "_SYSTEMD_OWNER_UID": "1000",
  "_SYSTEMD_SESSION": "2",
  "_SYSTEMD_SLICE": "user-1000.slice",
  "_SYSTEMD_UNIT": "session-2.scope",
  "_SYSTEMD_USER_SLICE": "-.slice",
  "_TRANSPORT": "syslog",
  "_UID": "1000",
  "__CURSOR": "s=a76fdfc1ffdf4a20840b5020b412ddf1;i=647c;b=40d85a243eef41ad8bc139adc4b69d1a;m=e009eeb;t=662bf4ddc5d73;x=e90a8c2a2b3b9e83",
  "__MONOTONIC_TIMESTAMP": "234921707",
  "__REALTIME_TIMESTAMP": "1797423644826995",
  "__SEQNUM": "25724",
  "__SEQNUM_ID": "a76fdfc1ffdf4a20840b5020b412ddf1"
}
```

```diff
lab@ubuntu-server:~$ diff -u <(cat raced_entry.json) <(cat full_entry.json)
--- /dev/fd/63	2026-12-16 13:36:55.146410461 +0000
+++ /dev/fd/62	2026-12-16 13:36:55.146410461 +0000
@@ -1,21 +1,33 @@
 {
-  "MESSAGE": "iter: 455",
+  "MESSAGE": "iter: 1000",
   "PRIORITY": "5",
   "SYSLOG_FACILITY": "1",
   "SYSLOG_IDENTIFIER": "very_fast_logs",
   "SYSLOG_TIMESTAMP": "Dec 16 12:20:44 ",
+  "_AUDIT_LOGINUID": "1000",
+  "_AUDIT_SESSION": "2",
   "_BOOT_ID": "40d85a243eef41ad8bc139adc4b69d1a",
+  "_CAP_EFFECTIVE": "0",
+  "_COMM": "logger",
   "_GID": "1000",
   "_HOSTNAME": "ubuntu-server",
   "_MACHINE_ID": "60486b2cf8084d4abc00dfcb1f99ffa6",
-  "_PID": "1695",
+  "_PID": "2240",
   "_RUNTIME_SCOPE": "system",
-  "_SOURCE_REALTIME_TIMESTAMP": "1797423644190327",
+  "_SELINUX_CONTEXT": "unconfined\n",
+  "_SOURCE_REALTIME_TIMESTAMP": "1797423644826983",
+  "_SYSTEMD_CGROUP": "/user.slice/user-1000.slice/session-2.scope",
+  "_SYSTEMD_INVOCATION_ID": "ea489868f00c422f8980cb9f05b34411",
+  "_SYSTEMD_OWNER_UID": "1000",
+  "_SYSTEMD_SESSION": "2",
+  "_SYSTEMD_SLICE": "user-1000.slice",
+  "_SYSTEMD_UNIT": "session-2.scope",
+  "_SYSTEMD_USER_SLICE": "-.slice",
   "_TRANSPORT": "syslog",
   "_UID": "1000",
-  "__CURSOR": "s=a76fdfc1ffdf4a20840b5020b412ddf1;i=625b;b=40d85a243eef41ad8bc139adc4b69d1a;m=df6e853;t=662bf4dd2a6db;x=6062b58d91642c9e",
-  "__MONOTONIC_TIMESTAMP": "234285139",
-  "__REALTIME_TIMESTAMP": "1797423644190427",
-  "__SEQNUM": "25179",
+  "__CURSOR": "s=a76fdfc1ffdf4a20840b5020b412ddf1;i=647c;b=40d85a243eef41ad8bc139adc4b69d1a;m=e009eeb;t=662bf4ddc5d73;x=e90a8c2a2b3b9e83",
+  "__MONOTONIC_TIMESTAMP": "234921707",
+  "__REALTIME_TIMESTAMP": "1797423644826995",
+  "__SEQNUM": "25724",
   "__SEQNUM_ID": "a76fdfc1ffdf4a20840b5020b412ddf1"
 }
```

# Resolution

That's it folks!

# References
- [^cwe]:[CWE-367: Time-of-check Time-of-use (TOCTOU) Race Condition](https://cwe.mitre.org/data/definitions/367.html)
