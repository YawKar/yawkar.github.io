+++
title = "[linux] Does `printk` have two rotation limits?"
date = 2026-12-27
[taxonomies]
tags= ["linux", "/dev/kmsg"]
+++

# Preamble

In the previous post [``"[linux] Flooding `/dev/kmsg`, does `printk` have rate limit?"``](../linux_flooding_devkmsg_does_printk_have_ratelimit) I've noticed that `printk` has been consistently rotating over a suspiciously nice number, namely 8192.

What better excuse to look into why?

# Why are there exactly 8192 messages?

The answer lies in how `printk` ring buffer is implemented in the kernel.
Surprisingly, it's implemented in two ring buffers<br>
[`linux:/kernel/printk/printk_ringbuffer.h#L95-L99`](https://github.com/torvalds/linux/blob/741be8d29b7ed4f9410ff8e70589e93b816f150a/kernel/printk/printk_ringbuffer.h#L95-L99):
```c
struct printk_ringbuffer {
  // 👀 This buffer stores descriptors (i.e. metadata).
  struct prb_desc_ring desc_ring;
  // 👀 This buffer stores messages' texts.
  struct prb_data_ring text_data_ring;
  atomic_long_t fail;
};
```

<br>

As texts and descriptors are stored in different independent rings, there are two independent buffers for them each with its own size. Let's find out how these sizes are calculated!

> Side note: there are actually **two** `printk` ring buffers! One is static, used in early boot and is compiled into the kernel binary, and the other one is dynamic, used when kernel starts to be able to use dynamic allocations!<br>
> [`linux:/kernel/printk/printk.c#L522-L524`](https://github.com/torvalds/linux/blob/741be8d29b7ed4f9410ff8e70589e93b816f150a/kernel/printk/printk.c#L522-L524):
> ```c
> static struct printk_ringbuffer printk_rb_dynamic;
> struct printk_ringbuffer *prb = &printk_rb_static;
> ```
> Despite this, they have the same internal implementation, and I will explore the static one.

# Digging `printk` source code

The `printk` ring buffer is instantiated using a macro.<br>
[`linux:/kernel/printk/printk.c#L519-L520`](https://github.com/torvalds/linux/blob/741be8d29b7ed4f9410ff8e70589e93b816f150a/kernel/printk/printk.c#L519-L520):
```c
_DEFINE_PRINTKRB(printk_rb_static, CONFIG_LOG_BUF_SHIFT - PRB_AVGBITS,
		 PRB_AVGBITS, &__log_buf[0]);
```

Which has the following parameters. (I grabbed a more general definition as it has these nice per-parameter comments.)<br>
[`linux:`](https://github.com/torvalds/linux/blob/master/kernel/printk/printk_ringbuffer.h#L295-L309):
```c,hl_lines=4-6
/**
 * DEFINE_PRINTKRB() - Define a ringbuffer.
 *
 * @name:        The name of the ringbuffer variable.
 * @descbits:    The number of descriptors as a power-of-2 value.
 * @avgtextbits: The average text data size per record as a power-of-2 value.
 *
 * This is a macro for defining a ringbuffer and all internal structures
 * such that it is ready for immediate use. See _DEFINE_PRINTKRB() for a
 * variant where the text data buffer can be specified externally.
 */
#define DEFINE_PRINTKRB(name, descbits, avgtextbits)				\
static char _##name##_text[1U << ((avgtextbits) + (descbits))]			\
			__aligned(__alignof__(unsigned long));			\
_DEFINE_PRINTKRB(name, descbits, avgtextbits, &_##name##_text[0])
```

There is an expected average for a `printk` message size<br>
[`linux:/kernel/printk/printk.c#L509-L514`](https://github.com/torvalds/linux/blob/741be8d29b7ed4f9410ff8e70589e93b816f150a/kernel/printk/printk.c#L509-L514):
```c
/*
 * Define the average message size. This only affects the number of
 * descriptors that will be available. Underestimating is better than
 * overestimating (too many available descriptors is better than not enough).
 */
#define PRB_AVGBITS 5	/* 32 character average length */
```

Then there's a configuration knob to control the number of descriptors.<br>
[`linux:/kernel/printk/printk.c#L516-L518`](https://github.com/torvalds/linux/blob/741be8d29b7ed4f9410ff8e70589e93b816f150a/kernel/printk/printk.c#L516-L518):
```c
#if CONFIG_LOG_BUF_SHIFT <= PRB_AVGBITS
#error CONFIG_LOG_BUF_SHIFT value too small.
#endif
```

Finally, there are symbols and variables that define both the length and the text buffer.<br>
[`linux:/kernel/printk/printk.c#L501-L507`](https://github.com/torvalds/linux/blob/741be8d29b7ed4f9410ff8e70589e93b816f150a/kernel/printk/printk.c#L501-L507):
```c,hl_lines=3 5
/* record buffer */
#define LOG_ALIGN __alignof__(unsigned long)
#define __LOG_BUF_LEN (1 << CONFIG_LOG_BUF_SHIFT)
#define LOG_BUF_LEN_MAX ((u32)1 << 31)
static char __log_buf[__LOG_BUF_LEN] __aligned(LOG_ALIGN);
static char *log_buf = __log_buf;
static u32 log_buf_len = __LOG_BUF_LEN;
```
I want to take a minute and make sure we are on the same page for the maths here.
```c
// Let's take CONFIG_LOG_BUF_SHIFT=18.
// Then the following declaration can be simplified.
_DEFINE_PRINTKRB(printk_rb_static, CONFIG_LOG_BUF_SHIFT - PRB_AVGBITS,
		 PRB_AVGBITS, &__log_buf[0]);
// Substitute.
_DEFINE_PRINTKRB(printk_rb_static, 18 - 5,
		 5, &__log_buf[0]);
// Simplify.
_DEFINE_PRINTKRB(printk_rb_static, 13,
		 5, &__log_buf[0]);
// At the same time we know how to calculate __LOG_BUF_LEN
#define __LOG_BUF_LEN (1 << CONFIG_LOG_BUF_SHIFT)
// Substitute and simplify.
#define __LOG_BUF_LEN 262144
```
That means, for `CONFIG_LOG_BUF_SHIFT=18`, we will have in available:
- `2^13 =` **8192 descriptors** for metadata
- and `262144` bytes for the texts of the messages.
> Why `262144` is correct?
> ```
> ExpectedMessageSize * NumberOfDescriptors =
> 2^PRB_AVGBITS * 2^(CONFIG_LOG_BUF_SHIFT - PRB_AVGBITS) =
> 2^5 * 2^13 =
> 2^18 = 2^CONFIG_LOG_BUF_SHIFT = 262144
> ```

# Resolution: `printk` ring buffer has two rotation limits!

1. Limit on **the total number of descriptors (i.e. messages)**! We calculated it above for a system with `CONFIG_LOG_BUF_SHIFT=18`, it is 8192.
2. Limit on **the byte capacity for the cumulative messages' texts**!

<br>

Remember, I used messages in form of `flood_XXXXX` it costs from 7 (`flood_0`) up to 11 (`flood_20000`) bytes.
```shell
lab:~$ echo -n "flood_0" | wc -c
7
lab:~$ echo -n "flood_20000" | wc -c
11
```
That's almost thrice less than the actual expected message size of 32.
With messages of such size we would rather bump into the limit of descriptors than the byte capacity.
That explains why I've bumped into 8192 consistently.

# Bonus: an example to bump into the byte capacity limit

```shell
lab:~$ cat observe.sh
#!/usr/bin/env bash
sudo sysctl kernel.printk_devkmsg="$1"
flood () {
  for i in $(seq 20000); do
    echo `printf 'x%.0s' {1..64}`;
  done
}
sudo bash -c "dmesg -C &&
  $(declare -f flood) &&
  flood > /dev/kmsg &&
  dmesg | grep -c xxxxxx &&
  dmesg | wc -l &&
  dmesg | tail -2
"
lab:~$ ./observe.sh on
kernel.printk_devkmsg = on
3276
3276
[ 4864.865287] xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
[ 4864.865599] xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

# References
- [The Linux Kernel source code (GitHub mirror)](https://github.com/torvalds/linux/blob/741be8d29b7ed4f9410ff8e70589e93b816f150a/kernel/printk/printk.c).
- [This blog: ``"[linux] Flooding `/dev/kmsg`, does `printk` have rate limit?"``](../linux_flooding_devkmsg_does_printk_have_ratelimit).
