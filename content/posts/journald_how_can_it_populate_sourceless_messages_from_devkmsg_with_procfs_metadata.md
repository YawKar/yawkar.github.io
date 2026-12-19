+++
title = "[journald] How can it populate sourceless messages from `/dev/kmsg` with `procfs` metadata?"
date = 2026-12-19
[taxonomies]
tags= ["journald"]
+++

`journald` writes part of its own logs to `/dev/kmsg` instead of writing them to the journals rightaway. But as I know there's no internal way of passing credentials through `/dev/kmsg` for an arbitrary userspace process ([in contrast, kernel defends its right to set `SYSLOG_FACILITY=0`](../journald_distinguishing_kernel_generated_messages_from_userspace_injected)).

Messages sent over `/dev/kmsg` lack their source's `_PID`/`_UID`/`_GID` creds (*if we take their content as an opaque string*).

But at the same time `journald` does somehow populate its own messages sent over `/dev/kmsg` with `/proc/_PID` metadata.

# How `journald` knows the source of a message from `/dev/kmsg`?

## Speculations on `[PID] <-> SYSLOG_PID`

Let's look at an example log and speculate on the connection between `SYSLOG_PID` field parsed by `journald` and the square bracketed note of the pid.

```shell,hl_lines=2 10 19
lab@ubuntu-server:~$ sudo dmesg | grep "user-1000.journal: Journal file uses a different sequence number ID, rotating."
[   11.365139] systemd-journald[331]: /var/log/journal/60486b2cf8084d4abc00dfcb1f99ffa6/user-1000.journal: Journal file uses a different sequence number ID, rotating.
lab@ubuntu-server:~$ journalctl _TRANSPORT=kernel -t systemd-journald -o json -n +1 |
> jq -S
{
  "MESSAGE": "/var/log/journal/60486b2cf8084d4abc00dfcb1f99ffa6/user-1000.journal: Journal file uses a different sequence number ID, rotating.",
  "PRIORITY": "6",
  "SYSLOG_FACILITY": "5",
  "SYSLOG_IDENTIFIER": "systemd-journald",
  "SYSLOG_PID": "331",
  "_BOOT_ID": "27565135667c46df8641ac8904726307",
  "_CAP_EFFECTIVE": "25402800cf",
  "_CMDLINE": "/usr/lib/systemd/systemd-journald",
  "_COMM": "systemd-journal",
  "_EXE": "/usr/lib/systemd/systemd-journald",
  "_GID": "0",
  "_HOSTNAME": "ubuntu-server",
  "_MACHINE_ID": "60486b2cf8084d4abc00dfcb1f99ffa6",
  "_PID": "331",
  "_RUNTIME_SCOPE": "system",
  "_SELINUX_CONTEXT": "unconfined\n",
  "_SOURCE_MONOTONIC_TIMESTAMP": "11365139",
  "_SYSTEMD_CGROUP": "/system.slice/systemd-journald.service",
  "_SYSTEMD_INVOCATION_ID": "f7c54fbd830146ae9dd632f2a6712130",
  "_SYSTEMD_SLICE": "system.slice",
  "_SYSTEMD_UNIT": "systemd-journald.service",
  "_TRANSPORT": "kernel",
  "_UID": "0",
  "__CURSOR": "s=9f823044d2444adbb51bdb897f022983;i=7a7a;b=27565135667c46df8641ac8904726307;m=ab6f84;t=662f834d574b0;x=e758c9a0a49ff871",
  "__MONOTONIC_TIMESTAMP": "11235204",
  "__REALTIME_TIMESTAMP": "1797668038079664",
  "__SEQNUM": "31354",
  "__SEQNUM_ID": "9f823044d2444adbb51bdb897f022983"
}
```

## Is `[PID]` enough?

**Hypothesis**: we can forge a message with format of `<PRI>identifier[PID]: message` and send it to `/dev/kmsg`. `journald` then will parse `[PID]` as `SYSLOG_PID`, `_PID` and then it'll populate the rest of the `/proc/_PID/*`-related fields.

Let's test the hypothesis! In the example below I run a sleepy python process on behalf of which I send a message about it through the `/dev/kmsg`.

```shell,hl_lines=16
lab@ubuntu-server:~$ python3 -u -c "import time; time.sleep(60); print('i am done')"
^Z
[1]+  Stopped                 python3 -u -c "import time; time.sleep(60); print('i am done')"
lab@ubuntu-server:~$ jobs -l
[1]+  1306 Stopped                 python3 -u -c "import time; time.sleep(60); print('i am done')"
lab@ubuntu-server:~$ echo "<30>python-userspace[1306]: message about the python process" |
> sudo tee /dev/kmsg
<30>python-userspace[1306]: message about the python process
lab@ubuntu-server:~$ sudo journalctl -o json-pretty _TRANSPORT=kernel -r -n 1 |
> jq -S
{
  "MESSAGE": "message about the python process",
  "PRIORITY": "6",
  "SYSLOG_FACILITY": "3",
  "SYSLOG_IDENTIFIER": "python-userspace",
  "SYSLOG_PID": "1306",
  "_BOOT_ID": "27565135667c46df8641ac8904726307",
  "_HOSTNAME": "ubuntu-server",
  "_MACHINE_ID": "60486b2cf8084d4abc00dfcb1f99ffa6",
  "_RUNTIME_SCOPE": "system",
  "_SOURCE_MONOTONIC_TIMESTAMP": "926133918",
  "_TRANSPORT": "kernel",
  "__CURSOR": "s=9f823044d2444adbb51bdb897f022983;i=7b0d;b=27565135667c46df8641ac8904726307;m=37317da0;t=662f86b6a0bee;x=6e01eef502da7d8d",
  "__MONOTONIC_TIMESTAMP": "925990304",
  "__REALTIME_TIMESTAMP": "1797668953787374",
  "__SEQNUM": "31501",
  "__SEQNUM_ID": "9f823044d2444adbb51bdb897f022983"
}
```

Test has confirmed that `journald` **does** indeed **parse** `[PID]` as `SYSLOG_PID`. <u>But</u> at the same time it **doesn't populate trusted fields** (such as `_PID`, `_EXE`, `_COMM`) based solely on `[PID]`/`SYSLOG_PID`.

## What if we name ourselves `systemd-journald` and mimic?

I'll use `PRIVAL = Syslog(5) * 8 + Info(6) = 46`:
```shell,hl_lines=12-13 15-19 22 24 26-29 31
lab@ubuntu-server:~$ systemctl show -p MainPID systemd-journald.service
MainPID=331
lab@ubuntu-server:~$ echo "<46>systemd-journald[331]: forged by root via kmsg" |
> sudo tee /dev/kmsg
<46>systemd-journald[331]: forged by root via kmsg
lab@ubuntu-server:~$ journalctl -u systemd-journald.service -n 1 -o json |
> jq -S
{
  "MESSAGE": "forged by root via kmsg",
  "PRIORITY": "6",
  "SYSLOG_FACILITY": "5",
  "SYSLOG_IDENTIFIER": "systemd-journald",
  "SYSLOG_PID": "331",
  "_BOOT_ID": "27565135667c46df8641ac8904726307",
  "_CAP_EFFECTIVE": "25402800cf",
  "_CMDLINE": "/usr/lib/systemd/systemd-journald",
  "_COMM": "systemd-journal",
  "_EXE": "/usr/lib/systemd/systemd-journald",
  "_GID": "0",
  "_HOSTNAME": "ubuntu-server",
  "_MACHINE_ID": "60486b2cf8084d4abc00dfcb1f99ffa6",
  "_PID": "331",
  "_RUNTIME_SCOPE": "system",
  "_SELINUX_CONTEXT": "unconfined\n",
  "_SOURCE_MONOTONIC_TIMESTAMP": "11453856333",
  "_SYSTEMD_CGROUP": "/system.slice/systemd-journald.service",
  "_SYSTEMD_INVOCATION_ID": "f7c54fbd830146ae9dd632f2a6712130",
  "_SYSTEMD_SLICE": "system.slice",
  "_SYSTEMD_UNIT": "systemd-journald.service",
  "_TRANSPORT": "kernel",
  "_UID": "0",
  "__CURSOR": "s=9f823044d2444adbb51bdb897f022983;i=7ba0;b=27565135667c46df8641ac8904726307;m=2aab375ef;t=662fadeec043c;x=447146d35d4b5865",
  "__MONOTONIC_TIMESTAMP": "11453822447",
  "__REALTIME_TIMESTAMP": "1797679481619516",
  "__SEQNUM": "31648",
  "__SEQNUM_ID": "9f823044d2444adbb51bdb897f022983"
}
```

So we can get the metadata populated but only if we have the identifier of `systemd-journald`?...

## Is there a way to detect the forgery? (a brief digression)

Let's look at the diff between the forged and the real message from the `systemd-journald.service`:
```diff
lab@ubuntu-server:~$ diff -u <(cat forged_message.json) <(cat real_message.json)
--- /dev/fd/63	2026-12-19 11:34:40.741627301 +0000
+++ /dev/fd/62	2026-12-19 11:34:40.742627313 +0000
@@ -1,5 +1,5 @@
 {
-  "MESSAGE": "forged by root via kmsg",
+  "MESSAGE": "/var/log/journal/60486b2cf8084d4abc00dfcb1f99ffa6/user-1000.journal: Journal file uses a different sequence number ID, rotating.",
   "PRIORITY": "6",
   "SYSLOG_FACILITY": "5",
   "SYSLOG_IDENTIFIER": "systemd-journald",
@@ -15,16 +15,16 @@
   "_PID": "331",
   "_RUNTIME_SCOPE": "system",
   "_SELINUX_CONTEXT": "unconfined\n",
-  "_SOURCE_MONOTONIC_TIMESTAMP": "11453856333",
+  "_SOURCE_MONOTONIC_TIMESTAMP": "11365139",
   "_SYSTEMD_CGROUP": "/system.slice/systemd-journald.service",
   "_SYSTEMD_INVOCATION_ID": "f7c54fbd830146ae9dd632f2a6712130",
   "_SYSTEMD_SLICE": "system.slice",
   "_SYSTEMD_UNIT": "systemd-journald.service",
   "_TRANSPORT": "kernel",
   "_UID": "0",
-  "__CURSOR": "s=9f823044d2444adbb51bdb897f022983;i=7ba0;b=27565135667c46df8641ac8904726307;m=2aab375ef;t=662fadeec043c;x=447146d35d4b5865",
-  "__MONOTONIC_TIMESTAMP": "11453822447",
-  "__REALTIME_TIMESTAMP": "1797679481619516",
-  "__SEQNUM": "31648",
+  "__CURSOR": "s=9f823044d2444adbb51bdb897f022983;i=7a7a;b=27565135667c46df8641ac8904726307;m=ab6f84;t=662f834d574b0;x=e758c9a0a49ff871",
+  "__MONOTONIC_TIMESTAMP": "11235204",
+  "__REALTIME_TIMESTAMP": "1797668038079664",
+  "__SEQNUM": "31354",
   "__SEQNUM_ID": "9f823044d2444adbb51bdb897f022983"
 }
```

Personally, I couldn't detect the forgery purely from the message alone. :)<br>
But there are other possible evidences:
- we can see a message about `sudo` summon a second earlier in the journal
    - although, an attacker inside a root-shell most probably has already deleted it
- we can build the kernel with `PRINTK_CALLER` feature which prepends all `/dev/kmsg` with thread ID (or cpu ID for other cases)
    - but it has its own limitations: a genuine `systemd-journald` worker thread can have TID different from the main/known TGID
- we can compare the message itself with what `journald` has in its source code
    - but templates can be forged too

The only real way to detect such a forgery is to use `audit` subsystem that will monitor all writes to `/dev/kmsg` and immediately send the event to a remote host.

## Reading the source code of `journald`

In the `journald-kmsg.c` special reader source code we see an interesting `if (is_us(identifier, pid))` that sets the `ClientContext* c` from which `journald-server.c` later reads the `_PID` and enriches the entry using `procfs` metadata.<br>
[systemd(v255):/src/journal/journald-kmsg.c#L267-L294](https://github.com/systemd/systemd/blob/v255/src/journal/journald-kmsg.c#L267-L294)
```c,linenos,hl_lines=8 13
if (LOG_FAC(priority) == LOG_KERN)
  iovec[n++] = IOVEC_MAKE_STRING("SYSLOG_IDENTIFIER=kernel");
else {
  pl -= syslog_parse_identifier((const char**) &p, &identifier, &pid);

  /* Avoid logging any new messages when we're processing messages generated by ourselves via
         * log_info() and friends to avoid infinite loops. */
  if (is_us(identifier, pid)) {
    if (!ratelimit_below(&s->kmsg_own_ratelimit))
      return;

    saved_log_max_level = log_get_max_level();
    c = s->my_context;
    log_set_max_level(LOG_NULL);
  }

  if (identifier) {
    syslog_identifier = strjoin("SYSLOG_IDENTIFIER=", identifier);
    if (syslog_identifier)
      iovec[n++] = IOVEC_MAKE_STRING(syslog_identifier);
  }

  if (pid) {
    syslog_pid = strjoin("SYSLOG_PID=", pid);
    if (syslog_pid)
      iovec[n++] = IOVEC_MAKE_STRING(syslog_pid);
  }
}
```

Let's inspect the `is_us` function too:<br>
[systemd(v255):/src/journal/journald-kmsg.c#L86-L97](https://github.com/systemd/systemd/blob/v255/src/journal/journald-kmsg.c#L86-L97)
```c,hl_lines=10-11
static bool is_us(const char *identifier, const char *pid) {
  pid_t pid_num;

  if (!identifier || !pid)
    return false;

  if (parse_pid(pid, &pid_num) < 0)
    return false;

  return pid_num == getpid_cached() &&
  streq(identifier, program_invocation_short_name);
}
```

We get `program_invocation_short_name` from the `libc` (`man 3 program_invocation_short_name`), while `getpid_cached()` is... just a `systemd`'s cached version of `getpid` syscall (`man 2 getpid`).

I've omitted a lot of lines to simplify the meaning.<br>
[systemd(v255):/src/basic/process-util.c#L1277-L1329](https://github.com/systemd/systemd/blob/v255/src/basic/process-util.c#L1277-L1329)
```c
pid_t getpid_cached(void) {
    pid_t new_pid;

    new_pid = raw_getpid();
    // ... a bit of omitted code
    cached_pid = new_pid;
    return new_pid;
    // ... a bit of omitted code
    default: /* Properly initialized */
        return current_value;
}
```

# Resolution

0. `journald` **populates trusted `procfs` fields only for** `/dev/kmsg` messages that provide both **an identifier and a pid matching `journald` itself**.
1. `journald` **trusts** `root`. We can only detect a forgery through `audit`/`eBPF` that will monitor `write` on `/dev/kmsg` and immediately hand it over to a remote SOC host.

# References
- `man 3 program_invocation_short_name` [web version from man7.org](https://man7.org/linux/man-pages/man3/program_invocation_short_name.3.html)
- `man 2 getpid` [web version from man7.org](https://man7.org/linux/man-pages/man2/getpid.2.html)
- [this blog: \[journald\] Distinguishing kernel-generated messages from userspace-injected](../journald_distinguishing_kernel_generated_messages_from_userspace_injected)
