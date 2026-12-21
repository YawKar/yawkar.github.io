+++
title = "[journald] Spoofing `_COMM` and `_CMDLINE`"
date = 2026-12-21
[taxonomies]
tags= ["journald"]
+++

There's a triplet of trusted* fields in a `journald` entry that should normally explain to us which binary or command sent the message: `_COMM`, `_EXE` and `_CMDLINE`. But should **we trust** all three of these fields?

> *trusted as in `man 7 systemd.journal-fields` (see `TRUSTED JOURNAL FIELDS` section)

# How to spoof both `_COMM` and `_CMDLINE`

Here I use `bash` built-in called `exec` that replaces the outer `bash -c` shell with the inner `bash -c` while setting its `argv[0]` to `/usr/sbin/sshd` and inside the inner shell I rewrite the `/proc/self/comm` to `sshd` using another built-in `printf`. I add `sleep 5` to the end to give some time for `journald` to gather the `procfs` metadata before the process dies.

```shell,hl_lines=2-3 14-16
lab@ubuntu-server:~$ systemd-cat bash -c '
exec -a /usr/sbin/sshd bash -c "
printf sshd > /proc/self/comm;
echo with spoofed cmdline and comm;
sleep 5"'
lab@ubuntu-server:~$ journalctl _COMM=sshd -n 1 -o json | jq -S
{
  "MESSAGE": "with spoofed cmdline and comm",
  "PRIORITY": "6",
  "_AUDIT_LOGINUID": "1000",
  "_AUDIT_SESSION": "1",
  "_BOOT_ID": "715dd715744746eba6201a04ceb906e0",
  "_CAP_EFFECTIVE": "0",
  "_CMDLINE": "/usr/sbin/sshd -c \"\\nprintf sshd > /proc/self/comm;\\necho with spoofed cmdline and comm;\\nsleep 5\"",
  "_COMM": "sshd",
  "_EXE": "/usr/bin/bash",
  "_GID": "1000",
  "_HOSTNAME": "ubuntu-server",
  "_MACHINE_ID": "60486b2cf8084d4abc00dfcb1f99ffa6",
  "_PID": "1199",
  "_RUNTIME_SCOPE": "system",
  "_SELINUX_CONTEXT": "unconfined\n",
  "_STREAM_ID": "309f1e3a73ff487e86661adeb33fcd55",
  "_SYSTEMD_CGROUP": "/user.slice/user-1000.slice/session-1.scope",
  "_SYSTEMD_INVOCATION_ID": "afb6793ebcc74813b0653fd5fa557fbc",
  "_SYSTEMD_OWNER_UID": "1000",
  "_SYSTEMD_SESSION": "1",
  "_SYSTEMD_SLICE": "user-1000.slice",
  "_SYSTEMD_UNIT": "session-1.scope",
  "_SYSTEMD_USER_SLICE": "-.slice",
  "_TRANSPORT": "stdout",
  "_UID": "1000",
  "__CURSOR": "s=a0d9e45eddb4461cb9f02ac486d92abe;i=8cbe;b=715dd715744746eba6201a04ceb906e0;m=f99a904;t=663230b40906f;x=2b0460b3b578cded",
  "__MONOTONIC_TIMESTAMP": "261728516",
  "__REALTIME_TIMESTAMP": "1797852024049775",
  "__SEQNUM": "36030",
  "__SEQNUM_ID": "a0d9e45eddb4461cb9f02ac486d92abe"
}
```

# How does it work

## What `exec -a NAME` does?

Let's strace it and see:

```shell,hl_lines=5 12 17
lab@ubuntu-server:~$ strace bash -c "
> exec -a abracadabra whoami
> " 2>&1 | grep execve
execve("/usr/bin/bash", ["bash", "-c", "\nexec -a abracadabra whoami\n"], 0x7ffe6f1c22e0 /* 22 vars */) = 0
execve("/usr/bin/whoami", ["abracadabra"], 0x63428210ed80 /* 22 vars */) = 0
lab@ubuntu-server:~$ man 2 execve |
> grep -A4 SYNOPSIS |
> tr -s ' '
SYNOPSIS
 #include <unistd.h>

 int execve(const char *pathname, char *const _Nullable argv[],
 char *const _Nullable envp[]);
lab@ubuntu-server:~$ bash -c "
> exec -a HELLO cat /proc/self/cmdline" |
> tr '\0' ' '
HELLO /proc/self/cmdline
```

It appears that `exec -a NAME`, indeed, simply passes `NAME` as `argv[0]` to the `execve` syscall, which the kernel then processes, setting `/proc/_PID/cmdline` to the `argv` strings joined with `\0` as a separator.

## What `printf NAME > /proc/self/comm` does?

Well, it overwrites what was written there before.

```shell
lab@ubuntu-server:~$ cat /proc/$BASHPID/comm
bash
lab@ubuntu-server:~$ printf HELLO > /proc/self/comm
lab@ubuntu-server:~$ cat /proc/$BASHPID/comm
HELLO
```

For those who don't know: `$BASHPID` expands to this (sub-)shell's `PID`.
```shell
lab@ubuntu-server:~$ man 1 bash |
> grep "BASHPID$" -A3 |
> tr -s ' '
 BASHPID
 Expands to the process ID of the current bash process. This differs from $$ under certain circum‐
 stances, such as subshells that do not require bash to be re-initialized. Assignments to BASHPID have
 no effect. If BASHPID is unset, it loses its special properties, even if it is subsequently reset.
```

# Resolution

Both `_COMM` and `_CMDLINE` can easily be spoofed by the sender process. The `_EXE` field isn't so easy to spoof as it (`/proc/_PID/exe`) is a symbolic link to the binary written by the kernel itself. I'll investigate it later with other means (`memfd` binaries for example) but for now I don't know any way to spoof `_EXE`.

# References
- `man 2 execve` [web version from man7.org](https://man7.org/linux/man-pages/man2/execve.2.html)
    - > argv is an array of pointers to strings passed to the new program
       as its command-line arguments.  By convention, the first of these
       strings (i.e., argv[0]) should contain the filename associated
       with the file being executed.  The argv array must be terminated
       by a null pointer.  (Thus, in the new program, argv[argc] will be
       a null pointer.)
- `man 1 bash` [web version from man7.org](https://man7.org/linux/man-pages/man1/bash.1.html)
