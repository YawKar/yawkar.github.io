+++
title = "[🧵][journald] Distinguishing kernel-generated messages from userspace-injected"
date = 2026-12-15
[taxonomies]
tags= ["loose_ends", "linux", "journald"]
+++

# Exposition

A running Linux kernel maintains a dozen of different ring buffers, one of them is the **devkmsg ring buffer** for kernel messages. It can be used from inside the kernel using `printk()`[^message logging with printk] functions and it's also exposed to userspace through a special character device `/dev/kmsg`[^devkmsg] (it's part of kernel abi!), we can read it and write to it! And it supports[^devkmsg] syslog `<N>` prefix!
```shell
lab@ubuntu-server:~$ ll /dev/kmsg
crw-r--r-- 1 root root 1, 11 Dec 15 14:05 /dev/kmsg
lab@ubuntu-server:~$ file /dev/kmsg
/dev/kmsg: character special (1/11)
```

According to **The Syslog Protocol**[^syslog protocol], it's possible to encode both priority and facility of a log-line using a single `<PRIVAL>` prefix where `PRIVAL` is defined as:
```
PRIVAL = (Facility * 8) + Severity
# Examples:
1  = (Kernel        * 8) + Alert         = (0 * 8) + 1
7  = (Kernel        * 8) + Debug         = (0 * 8) + 7
14 = (User          * 8) + Informational = (1 * 8) + 6
28 = (System Daemon * 8) + Warning       = (3 * 8) + 4
```

# Rising action

What if we try to forge a kernel-generated message by using `<PRIVAL>` with `Facility=Kernel=0` and, say, `Priority=Informational=6`?

```shell
lab@ubuntu-server:~$ echo "<6>forged message" | sudo tee /dev/kmsg
<6>forged message
lab@ubuntu-server:~$ journalctl MESSAGE="forged message" -o json-pretty --output-fields MESSAGE,PRIORITY,_TRANSPORT,SYSLOG_IDENTIFIER,SYSLOG_FACILITY
{
    "MESSAGE" : "forged message",
    "PRIORITY" : "6",
    "SYSLOG_FACILITY" : "1"
    "_TRANSPORT" : "kernel",
    "_BOOT_ID" : "3e6edab261834fe0845cd93549b301e5",
    "__SEQNUM" : "21975",
    "__SEQNUM_ID" : "cb32c77aa6854cc5b13a246576f1181a",
    "__REALTIME_TIMESTAMP" : "1797350874616998",
    "__MONOTONIC_TIMESTAMP" : "7328524021",
    "__CURSOR" : "s=cb32c77aa6854cc5b13a246576f1181a;i=55d7;b=3e6edab261834fe0845cd93549b301e5>
}
```

For some reason that we'll find out later `SYSLOG_FACILITY` was set to 1 which means user, not kernel. Let's try to send a message with facility set to 3 (system daemon) and the same severity. `(3 * 8) + 6 = 30`.

```shell
lab@ubuntu-server:~$ echo "<30>hello from system daemon" | sudo tee /dev/kmsg
<30>hello from system daemon
lab@ubuntu-server:~$ journalctl MESSAGE="hello from system daemon" -o json-pretty --output-fields MESSAGE,PRIORITY,_TRANSPORT,SYSLOG_IDENTIFIER,SYSLOG_FACILITY
{
        "MESSAGE" : "hello from system daemon",
        "PRIORITY" : "6"
        "SYSLOG_FACILITY" : "3",
        "_TRANSPORT" : "kernel",
        "__REALTIME_TIMESTAMP" : "1797351244441550",
        "__SEQNUM" : "21982",
        "__SEQNUM_ID" : "cb32c77aa6854cc5b13a246576f1181a",
        "__CURSOR" : "s=cb32c77aa6854cc5b13a246576f1181a;i=55de;b=3e6edab261834fe0845cd93549b301e5>
        "__MONOTONIC_TIMESTAMP" : "7698348572",
        "_BOOT_ID" : "3e6edab261834fe0845cd93549b301e5",
}
```

It set the correct facility! So what do we have:
1. In case we set `SYSLOG_FACILITY=0` (kernel) it changes it to `SYSLOG_FACILITY=1` (user).
2. Otherwise it allows the given `SYSLOG_FACILITY`.

# Climax

Although half-way through digging I found that this behaviour was explicitly described in the admin-guide about devkmsg[^devkmsg], I still wanted to see the code. [linux:/kernel/printk/printk.c#L739-L799](https://github.com/torvalds/linux/blob/741be8d29b7ed4f9410ff8e70589e93b816f150a/kernel/printk/printk.c#L739-L799):
```c,hl_lines=6 40-42 52-53,linenos,linenostart=739
static ssize_t devkmsg_write(struct kiocb *iocb, struct iov_iter *from)
{
	char *buf, *line;
	int level = default_message_loglevel;
    // 👀 it sets LOG_USER by default!
	int facility = 1;	/* LOG_USER */
	struct file *file = iocb->ki_filp;
	struct devkmsg_user *user = file->private_data;
	size_t len = iov_iter_count(from);
	ssize_t ret = len;

	if (len > PRINTKRB_RECORD_MAX)
		return -EINVAL;

	/* Ignore when user logging is disabled. */
	if (devkmsg_log & DEVKMSG_LOG_MASK_OFF)
		return len;

	/* Ratelimit when not explicitly enabled. */
	if (!(devkmsg_log & DEVKMSG_LOG_MASK_ON)) {
		if (!___ratelimit(&user->rs, current->comm))
			return ret;
	}

	buf = kmalloc(len+1, GFP_KERNEL);
	if (buf == NULL)
		return -ENOMEM;

	buf[len] = '\0';
	if (!copy_from_iter_full(buf, len, from)) {
		kfree(buf);
		return -EFAULT;
	}

	/*
	 * Extract and skip the syslog prefix <[0-9]*>. Coming from userspace
	 * the decimal value represents 32bit, the lower 3 bit are the log
	 * level, the rest are the log facility.
	 *
	 * If no prefix or no userspace facility is specified, we
	 * enforce LOG_USER, to be able to reliably distinguish
	 * kernel-generated messages from userspace-injected ones.
	 */
	line = buf;
	if (line[0] == '<') {
		char *endp = NULL;
		unsigned int u;

		u = simple_strtoul(line + 1, &endp, 10);
		if (endp && endp[0] == '>') {
			level = LOG_LEVEL(u);
			if (LOG_FACILITY(u) != 0)
				facility = LOG_FACILITY(u);
			endp++;
			line = endp;
		}
	}

	devkmsg_emit(facility, level, "%s", line);
	kfree(buf);
	return ret;
}
```

# Resolution

So as we can see from the docs and the code there is a way to distinguish kernel-generated and userspace-injected messages from `/dev/kmsg` ring buffer.

# References
- [^message logging with printk]:[The Linux Kernel documentation: Core API: Message logging with printk](https://www.kernel.org/doc/html/v7.3/core-api/printk-basics.html)
- [^devkmsg]:[The Linux Kernel documentation: Linux ABI: /dev/kmsg](https://www.kernel.org/doc/html/v7.3/admin-guide/abi-testing.html#abi-dev-kmsg)
    - > The logged line can be prefixed with a <N> syslog prefix, which carries the syslog priority and facility. The single decimal prefix number is composed of the 3 lowest bits being the syslog priority and the next 8 bits the syslog facility number.
    - > Every write() to the opened device node places a log entry in the kernel’s printk buffer.
    - > It is not possible to inject messages from userspace with the facility number LOG_KERN (0), to make sure that the origin of the messages can always be reliably determined.
- [^syslog protocol]:[The Syslog Protocol (Section 6.2.1: PRI)](https://www.rfc-editor.org/rfc/rfc5424.html#section-6.2.1)
