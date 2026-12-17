+++
title = "[🧵][journald] \"Back to the Future\" or clock drift between `_SOURCE_MONOTONIC_TIMESTAMP` and `__MONOTONIC_TIMESTAMP`"
date = 2026-12-17
[taxonomies]
tags= ["loose_ends", "journald", "linux", "clocks"]
+++

# Intro

In my recent experiments with `journald` I've stumbled upon an interesting case. When I sent a message through `/dev/kmsg` and then read it through `journalctl` it showed that kernel's `_SOURCE_MONOTONIC_TIMESTAMP` was ahead of `journald`'s `__MONOTONIC_TIMESTAMP` which approximates the time of the write made.

```shell
lab@ubuntu-server:~$ man systemd.journal-fields |
> grep -A3 __MONOTONIC_TIMESTAMP= |
> tr -s ' '
 __MONOTONIC_TIMESTAMP=
 The monotonic time (CLOCK_MONOTONIC) at the point in time the entry was received by the journal in
 microseconds, formatted as a decimal string. To be useful as an address for the entry, this should be
 combined with the boot ID in "_BOOT_ID=".
```

# Setup

Here's the setup (I'll use `LOG_USER(1)` facility with `Informational(6)` severity, thus `1*8 + 6 = 14` as `<PRIVAL>`):

```shell
lab@ubuntu-server:~$ cat <<EOF > the_line
> <14>\
> when this baby hits 88 miles per hour \
> you're gonna see some serious shit.
> EOF
```
```shell,hl_lines=12 15 22
lab@ubuntu-server:~$ sudo cp the_line /dev/kmsg
lab@ubuntu-server:~$ journalctl _TRANSPORT=kernel -o json -n 1 -r |
> jq -S
{
  "MESSAGE": "when this baby hits 88 miles per hour you're gonna see some serious shit.",
  "PRIORITY": "6",
  "SYSLOG_FACILITY": "1",
  "_BOOT_ID": "e409ec0af2a74664a9ddef38abf4dc63",
  "_HOSTNAME": "ubuntu-server",
  "_MACHINE_ID": "60486b2cf8084d4abc00dfcb1f99ffa6",
  "_RUNTIME_SCOPE": "system",
  "_SOURCE_MONOTONIC_TIMESTAMP": "2542963849",
  "_TRANSPORT": "kernel",
  "__CURSOR": "s=8aa55f97ac6e4c00bc0fd3134cd125e0;i=6ac1;b=e409ec0af2a74664a9ddef38abf4dc63;m=978f5e39;t=662d379295a5e;x=459238db1df32387",
  "__MONOTONIC_TIMESTAMP": "2542755385",
  "__REALTIME_TIMESTAMP": "1797510270638686",
  "__SEQNUM": "27329",
  "__SEQNUM_ID": "8aa55f97ac6e4c00bc0fd3134cd125e0"
}
lab@ubuntu-server:~$ journalctl _TRANSPORT=kernel -o json -n 1 -r |
> jq '(._SOURCE_MONOTONIC_TIMESTAMP | tonumber) - (.__MONOTONIC_TIMESTAMP | tonumber)'
208464
```

`journald`'s write timestamp is `~208` milliseconds behind the kernel's devkmsg emit timestamp.
Isn't it interesting?

Let's see which clocks does the kernel and the `journald` use for these timestamps.

# `journald`

**Question: what does `journald` use to set `__MONOTONIC_TIMESTAMP` of an entry?**

Call chain to when `journald` sets the kernel's `_SOURCE_MONOTONIC_TIMESTAMP`:
- `journald` parses the `_SOURCE_MONOTONIC_TIMESTAMP` [systemd(v255):/src/journal/journald-kmsg.c#L173](https://github.com/systemd/systemd/blob/v255/src/journal/journald-kmsg.c#L173) from the kernel message header
- then it sets it  [systemd(v255):/src/journal/journald-kmsg.c#L256-L257](https://github.com/systemd/systemd/blob/v255/src/journal/journald-kmsg.c#L256-L257)

Call chain to when `journald` stores its own `__MONOTONIC_TIMESTAMP`:
- then it goes to `server_dispatch_message()` [systemd(v255):/src/journal/journald-server.c#L1208](https://github.com/systemd/systemd/blob/v255/src/journal/journald-server.c#L1208)
- which goes to `server_dispatch_message_real()` [systemd(v255):/src/journal/journald-server.c#L1032](https://github.com/systemd/systemd/blob/v255/src/journal/journald-server.c#L1032)
- and then `server_write_to_journal()` [systemd(v255):/src/journal/journald-server.c#L897](https://github.com/systemd/systemd/blob/v255/src/journal/journald-server.c#L897)
- where it creates `struct dual_timestamp ts;` [systemd(v255):/src/journal/journald-server.c#L905](https://github.com/systemd/systemd/blob/v255/src/journal/journald-server.c#L905)
- and populates it `sd_event_now(s->event, CLOCK_MONOTONIC, &ts.monotonic)` [systemd(v255):/src/journal/journald-server.c#L917](https://github.com/systemd/systemd/blob/v255/src/journal/journald-server.c#L917)
- **the function we need to investigate is:** `sd_event_now` [systemd(v255):/src/libsystemd/sd-event/sd-event.c#L4940-L4957](https://github.com/systemd/systemd/blob/v255/src/libsystemd/sd-event/sd-event.c#L4940-L4957)
- then `journal_file_append_entry` [systemd(v255):/src/libsystemd/sd-journal/journal-file.c#L2500](https://github.com/systemd/systemd/blob/v255/src/libsystemd/sd-journal/journal-file.c#L2500)
- `journal_file_append_entry_internal` [systemd(v255):/src/libsystemd/sd-journal/journal-file.c#L2285](https://github.com/systemd/systemd/blob/v255/src/libsystemd/sd-journal/journal-file.c#L2285)
- `o->entry.monotonic = htole64(ts->monotonic);` [systemd(v255):/src/libsystemd/sd-journal/journal-file.c#L2366](https://github.com/systemd/systemd/blob/v255/src/libsystemd/sd-journal/journal-file.c#L2366)
- and then it's written in a compact way.

In journalctl it's used like so:
- `r = sd_journal_get_monotonic_usec(j, &monotonic, &journal_boot_id);` [systemd(v255):/src/shared/logs-show.c#L818](https://github.com/systemd/systemd/blob/v255/src/shared/logs-show.c#L818)
- where it reads it `uint64_t t = le64toh(o->entry.monotonic);` [systemd(v255):/src/libsystemd/sd-journal/sd-journal.c#L2542](https://github.com/systemd/systemd/blob/v255/src/libsystemd/sd-journal/sd-journal.c#L2542).

**But the main thing** is `sd_event_now(s->event, CLOCK_MONOTONIC, &ts.monotonic)` that uses either the event's cached monotonic timestamp or gets a new one from `now(clock /*CLOCK_MONOTONIC*/)` [systemd(v255):/src/basic/time-util.c#L51-L57](https://github.com/systemd/systemd/blob/v255/src/basic/time-util.c#L51-L57) which uses `clock_gettime(clock_id /*CLOCK_MONOTONIC*/, &ts)` from `libc`.

And `man 2 clock_gettime` shows us:
```shell
lab@ubuntu-server:~$ man 2 clock_gettime  |
> grep -A10 CLOCK_MONOTONIC$ |
> tr -s ' '
 CLOCK_MONOTONIC
 A nonsettable system-wide clock that represents monotonic time since—as described by POSIX—"some un‐
 specified point in the past". On Linux, that point corresponds to the number of seconds that the sys‐
 tem has been running since it was booted.

 The CLOCK_MONOTONIC clock is not affected by discontinuous jumps in the system time (e.g., if the sys‐
 tem administrator manually changes the clock), but is affected by frequency adjustments. This clock
 does not count time that the system is suspended. All CLOCK_MONOTONIC variants guarantee that the time
 returned by consecutive calls will not go backwards, but successive calls may—depending on the archi‐
 tecture—return identical (not-increased) time values.
```
Frome the source code of `glibc` (*I simplified it a bit*) we can see the following:<br>
[glibc(2.39):/sysdeps/unix/sysv/linux/clock_gettime.c](https://sourceware.org/git/?p=glibc.git;a=blob;f=sysdeps/unix/sysv/linux/clock_gettime.c;h=f10a289f791b00b9d333750f6b861b14d674800a;hb=refs/heads/release/2.39/master)
```c,hl_lines=7-8 12 19
/* Get current value of CLOCK and store it in TP.  */
int
__clock_gettime64 (clockid_t clock_id, struct __timespec64 *tp)
{
  int r;
  // 👀 if the kernel exposed dl_vdso_clock_gettime64 function pointer
  int (*vdso_time64) (clockid_t clock_id, struct __timespec64 *tp)
    = GLRO(dl_vdso_clock_gettime64);
  if (vdso_time64 != NULL)
  {
    // 👀 we use it!
    r = INTERNAL_VSYSCALL_CALL (vdso_time64, 2, clock_id, tp);
    if (r == 0)
      return 0;
    return INLINE_SYSCALL_ERROR_RETURN_VALUE (-r);
  }

  // 👀 otherwise fallback to an honest syscall
  r = INTERNAL_SYSCALL_CALL (clock_gettime64, clock_id, tp);
  if (r == 0)
    return 0;
  if (r != -ENOSYS)
    return INLINE_SYSCALL_ERROR_RETURN_VALUE (-r);

  return INLINE_SYSCALL_ERROR_RETURN_VALUE (-r);
}
```

vDSO (virtual dynamic shared object) is an optimization that allows userspace to use fast variants of some syscalls (with fallback to them otherwise) that don't require context switching to the kernel. More about it: `man 7 vdso`.

On x86 we have the following entry point for `vdso_clock_gettime64` in the kernel:<br>
[linux(v7.3):/arch/x86/entry/vdso/common/vclock_gettime.c#L74-L77](https://github.com/torvalds/linux/blob/v7.3/arch/x86/entry/vdso/common/vclock_gettime.c#L74-L77)
```c
int __vdso_clock_gettime64(clockid_t clock, struct __kernel_timespec *ts)
{
  return __cvdso_clock_gettime(clock, ts);
}
```
And it goes to the vdso lib:<br>
[linux(v7.3):/lib/vdso/gettimeofday.c#L316-L320](https://github.com/torvalds/linux/blob/v7.3/lib/vdso/gettimeofday.c#L316-L320)
```c
static __maybe_unused int
__cvdso_clock_gettime(clockid_t clock, struct __kernel_timespec *ts)
{
  // 👀 __arch_get_vdso_u_time_data() returns a pointer
  // 👀 to a read-only page that the kernel periodically
  // 👀 updates with the last `basetime`, `cycle_last`,
  // 👀 and NTP-adjusted scaling factors `mult`, `shift`
  return __cvdso_clock_gettime_data(__arch_get_vdso_u_time_data(), clock, ts);
}
```

And here we see another fallback:<br>
[linux(v7.3):/lib/vdso/gettimeofday.c#L303-L314](https://github.com/torvalds/linux/blob/v7.3/lib/vdso/gettimeofday.c#L303-L314)
```c
static int
__cvdso_clock_gettime_data(const struct vdso_time_data *vd, clockid_t clock,
         struct __kernel_timespec *ts)
{
  bool ok;
  ok = __cvdso_clock_gettime_common(vd, clock, ts);
  if (unlikely(!ok))
    // 👀 we'll ignore this one as unlikely to be called :)
    return clock_gettime_fallback(clock, ts);
  return 0;
}
```

[linux(v7.3):/lib/vdso/gettimeofday.c#L274-L301](https://github.com/torvalds/linux/blob/v7.3/lib/vdso/gettimeofday.c#L274-L301)
```c,hl_lines=16-17 27
static __always_inline bool
__cvdso_clock_gettime_common(const struct vdso_time_data *vd, clockid_t clock,
           struct __kernel_timespec *ts)
{
  const struct vdso_clock *vc = vd->clock_data;
  u32 msk;

  if (!vdso_clockid_valid(clock))
    return false;

  /*
   * Convert the clockid to a bitmask and use it to check which
   * clocks are handled in the VDSO directly.
   */
  msk = 1U << clock;
  if (likely(msk & VDSO_HRES))
    vc = &vc[CS_HRES_COARSE];
  else if (msk & VDSO_COARSE)
    return do_coarse(vd, &vc[CS_HRES_COARSE], clock, ts);
  else if (msk & VDSO_RAW)
    vc = &vc[CS_RAW];
  else if (msk & VDSO_AUX)
    return do_aux(vd, clock, ts);
  else
    return false;

  return do_hres(vd, vc, clock, ts);
}
```

What `vdso_clock *vc` will be used for our `CLOCK_MONOTONIC`? The answer lays in the definitions of datapage:<br>
[linux(v7.3):/include/vdso/datapage.h#L35-L38](https://github.com/torvalds/linux/blob/v7.3/include/vdso/datapage.h#L35-L38)
```c
#define VDSO_HRES  (BIT(CLOCK_REALTIME) | \
       BIT(CLOCK_MONOTONIC) | \
       BIT(CLOCK_BOOTTIME) | \
       BIT(CLOCK_TAI))
```

Then we see the `do_hres`:<br>
[linux(v7.3):/lib/vdso/gettimeofday.c#L170-L192](https://github.com/torvalds/linux/blob/v7.3/lib/vdso/gettimeofday.c#L170-L192)
```c,hl_lines=21
static __always_inline
bool do_hres(const struct vdso_time_data *vd, const struct vdso_clock *vc,
       clockid_t clk, struct __kernel_timespec *ts)
{
  u64 sec, ns;
  u32 seq;

  /* Allows to compile the high resolution parts out */
  if (!__arch_vdso_hres_capable())
    return false;

  // 👀 seqlock reader loop to eliminate torn reads
  do {
    // 👀 this is a special case when the process
    // 👀 is inside a non-root Time Namespace: man 7 time_namespaces
    // 👀 we'll ignore it
    if (vdso_read_begin_timens(vc, &seq))
      return do_hres_timens(vd, vc, clk, ts);

    // 👀 that's the timestamp we're looking for!
    if (!vdso_get_timestamp(vd, vc, clk, &sec, &ns))
      return false;
  } while (vdso_read_retry(vc, seq));

  vdso_set_timespec(ts, sec, ns);

  return true;
}
```

And finally the timestamping function:<br>
[linux(v7.3):/lib/vdso/gettimeofday.c#L112-L130](https://github.com/torvalds/linux/blob/v7.3/lib/vdso/gettimeofday.c#L112-L130)
```c,hl_lines=12 17
static __always_inline
bool vdso_get_timestamp(const struct vdso_time_data *vd, const struct vdso_clock *vc,
      unsigned int clkidx, u64 *sec, u64 *ns)
{
  const struct vdso_timestamp *vdso_ts = &vc->basetime[clkidx];
  u64 cycles;

  if (unlikely(!vdso_clocksource_ok(vc)))
    return false;

  // 👀 getting the raw cpu counter
  cycles = __arch_get_hw_counter(vc->clock_mode, vd);
  if (unlikely(!vdso_cycles_ok(cycles)))
    return false;

  // 👀 crucially: we apply adjustments to the raw counter
  *ns = vdso_calc_ns(vc, cycles, vdso_ts->nsec);
  *sec = vdso_ts->sec;

  return true;
}
```

I thought it would be the thing **but there's another layer of indirection**, the following `vdso_calc_ns` implementation **isn't used on x86**, below I'll show the real thing on x86. But let this one be for the funny commentary:<br>
[linux(v7.3):/lib/vdso/gettimeofday.c#L60-L72](https://github.com/torvalds/linux/blob/v7.3/lib/vdso/gettimeofday.c#L60-L72)
```c
/*
 * Default implementation which works for all sane clocksources. That
 * obviously excludes x86/TSC.
 */
static __always_inline u64 vdso_calc_ns(const struct vdso_clock *vc, u64 cycles, u64 base)
{
  u64 delta = (cycles - vc->cycle_last) & VDSO_DELTA_MASK(vc);

  if (likely(vdso_delta_ok(vc, delta)))
    return vdso_shift_ns((delta * vc->mult) + base, vc->shift);

  return mul_u64_u32_add_u64_shr(delta, vc->mult, base, vc->shift);
}
```

The `vdso_calc_ns` on x86 is here:<br>
[linux(v7.3):/arch/x86/include/asm/vdso/gettimeofday.h#L193-L240](https://github.com/torvalds/linux/blob/v7.3/arch/x86/include/asm/vdso/gettimeofday.h#L193-L240)
```c,hl_lines=43 46
/*
 * x86 specific calculation of nanoseconds for the current cycle count
 *
 * The regular implementation assumes that clocksource reads are globally
 * monotonic. The TSC can be slightly off across sockets which can cause
 * the regular delta calculation (@cycles - @last) to return a huge time
 * jump.
 *
 * Therefore it needs to be verified that @cycles are greater than
 * @vd->cycles_last. If not then use @vd->cycles_last, which is the base
 * time of the current conversion period.
 *
 * This variant also uses a custom mask because while the clocksource mask of
 * all the VDSO capable clocksources on x86 is U64_MAX, the above code uses
 * U64_MASK as an exception value, additionally arch_vdso_cycles_ok() above
 * declares everything with the MSB/Sign-bit set as invalid. Therefore the
 * effective mask is S64_MAX.
 */
static __always_inline u64 vdso_calc_ns(const struct vdso_clock *vc, u64 cycles, u64 base)
{
  u64 delta = cycles - vc->cycle_last;

  /*
   * Negative motion and deltas which can cause multiplication
   * overflow require special treatment. This check covers both as
   * negative motion is guaranteed to be greater than @vc::max_cycles
   * due to unsigned comparison.
   *
   * Due to the MSB/Sign-bit being used as invalid marker (see
   * arch_vdso_cycles_ok() above), the effective mask is S64_MAX, but that
   * case is also unlikely and will also take the unlikely path here.
   */
  if (unlikely(delta > vc->max_cycles)) {
    /*
     * Due to the above mentioned TSC wobbles, filter out
     * negative motion.  Per the above masking, the effective
     * sign bit is now bit 62.
     */
    if (delta & (1ULL << 62))
      return base >> vc->shift;

    /* Handle multiplication overflow gracefully */
    return mul_u64_u32_add_u64_shr(delta & S64_MAX, vc->mult, base, vc->shift);
  }

  return ((delta * vc->mult) + base) >> vc->shift;
}
#define vdso_calc_ns vdso_calc_ns
```

**Answer: `journald` uses NTP-adjusted, globally synchronized across all CPUs clock.**

# Linux kernel

**Question: what does the Linux kernel use to set `_SOURCE_MONOTONIC_TIMESTAMP` of a message in `/dev/kmsg`?**

Call chain:
- `devkmsg_write` [linux(v7.3):/kernel/printk/printk.c#L739](https://github.com/torvalds/linux/blob/v7.3/kernel/printk/printk.c#L739) is the entry point for messages written to `/dev/kmsg`, it calls
- `devkmsg_emit` which calls
- `vprintk_emit` which calls
- `vprintk_store` [linux(v7.3):/kernel/printk/printk.c#L2290-L2296](https://github.com/torvalds/linux/blob/v7.3/kernel/printk/printk.c#L2290-L2296) which queries
- `local_clock()` [linux(v7.3):/kernel/sched/clock.c#L317-L324](https://github.com/torvalds/linux/blob/v7.3/kernel/sched/clock.c#L317-L324) which calls
- `local_clock_noinstr()` which calls
- either `sched_clock_local()` or `sched_clock_noinstr()` and that's where it becomes harder to understand when and what exactly is used to get the time but what needs to be known is that it's **per-CPU hardware counter** so **no global synchronization, no locks, no NTP-adjustment**!

**Answer: the Linux kernel uses fast per-CPU hardware counters without any locks, synchronizations and NTP-adjustments.**

# Resolution

So `_SOURCE_MONOTONIC_TIMESTAMP` from the Linux kernel can be ahead of `__MONOTONIC_TIMESTAMP` from `journald` because the latter is NTP-adjusted to match the true wall-clock rate (e.g. by slowing down if the hardware crystal runs fast) while the former isn't.

It was exhausting to find all these source code excerpts. The Linux kernel's section is by far easier to understand than all the convoluted and hard to follow intricacies of `journald`<->`glibc`<->`vdso`<->`x86 tsc customizations` integrations.

# References
- `man 7 vdso` [web version from man7.org](https://man7.org/linux/man-pages/man7/vdso.7.html)
