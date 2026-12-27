+++
title = "[linux] Flooding `/dev/kmsg`, does `printk` have rate limit?"
date = 2026-12-27
[taxonomies]
tags= ["linux", "/dev/kmsg"]
+++

I omit the introduction to what is the `/dev/kmsg` ring, you can familiarise yourself with it in [my other post about kernel messages](../journald_distinguishing_kernel_generated_messages_from_userspace_injected).

# There are different modes for `printk`

As currently stated in [Linux Kernel Admin-Guide](https://docs.kernel.org/admin-guide/sysctl/kernel.html#printk-devkmsg), there are three modes available:
1. `ratelimit`: uses `kernel.printk_ratelimit` (default is 5 seconds) and `kernel.printk_ratelimit_burst` (default is 10 messages).
2. `on`: enables unlimited logging from user-space.
3. `off`: disables logging to `/dev/kmsg` completely.

# Let's observe them in action

First, I create a handy script to reuse the setup:
```shell
lab:~$ cat observe.sh && chmod +x observe.sh
#!/usr/bin/env bash

sudo sysctl kernel.printk_devkmsg="$1"

flood () {
  for i in $(seq 20000); do
    echo flood_$i;
  done
}

sudo bash -c "dmesg -C &&
  $(declare -f flood) &&
  flood > /dev/kmsg &&
  dmesg | grep -c "flood_" &&
  dmesg | tail -3
"
```

Now the observations.

```shell
lab:~$ ./observe.sh ratelimit
kernel.printk_devkmsg = ratelimit
10
[13108.165613] flood_9
[13108.165615] flood_10
[13108.203729] printk: bash: 19990 output lines suppressed due to ratelimiting
```

```shell
lab:~$ ./observe.sh on
kernel.printk_devkmsg = on
8192
[13207.051280] flood_19998
[13207.051283] flood_19999
[13207.051285] flood_20000
```

```shell
lab:~$ ./observe.sh off
kernel.printk_devkmsg = off
bash: line 9: /dev/kmsg: Operation not permitted
```

Okay, nice.

# Bypassing the rate limiter

But what if the `flood` function will echo messages not through a single output redirection, which creates a single file descriptor to `/dev/kmsg` for all messages, but through **multiple file descriptors**?

Here's the updated script. I highlighted the changed lines.
```shell,hl_lines=8 14
lab:~$ cat observe.sh
#!/usr/bin/env bash

sudo sysctl kernel.printk_devkmsg="$1"

flood () {
  for i in $(seq 20000); do
    echo flood_$i > /dev/kmsg;
  done
}

sudo bash -c "dmesg -C &&
  $(declare -f flood) &&
  flood &&
  dmesg | grep -c "flood_" &&
  dmesg | tail -3
"
```

<br>

It doesn't make sense to test it on `kernel.printk_devkmsg=off`, so I skip it.

<br>

```shell
lab:~$ ./observe.sh on
kernel.printk_devkmsg = on
8192
[  199.701142] flood_19998
[  199.701149] flood_19999
[  199.701157] flood_20000
```
Nothing has changed for `kernel.printk_devkmsg=on`.

<br>

```shell
lab:~$ ./observe.sh ratelimit
kernel.printk_devkmsg = ratelimit
8192
[  202.317245] flood_19998
[  202.317259] flood_19999
[  202.317272] flood_20000
```
Woah! We went from 10 up to 8192! The explanation is simple: **rate limit works per opened file descriptor**!

# Resolution

Yes, `printk` does have a rate limiting feature, but it's quite basic.

# References
- [Linux Kernel Admin-Guide: `printk-devkmsg`](https://docs.kernel.org/admin-guide/sysctl/kernel.html#printk-devkmsg).
