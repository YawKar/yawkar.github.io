+++
title = "[journald] How rate limiters work?"
date = 2026-12-24
[taxonomies]
tags= ["journald"]
+++

# There are two main options for rate limiting

- `RateLimitIntervalSec`: a time span during which `journald` processes messages up to the limit
    - default: `30s`
    - *N.B.*: `journald` uses fixed time chunks (windows), not a sliding window, that said, a chunk starts dynamically and is triggered by an incoming message
    - *N.B.*: the next time a message arrives after the last window has expired `journald` lazily emits a notice message summarizing how many messages were suppressed during that window
- `RateLimitBurst`: how many messages can a service log to `journald` during this `RateLimitIntervalSec` window until `journald` starts to drop them
    - default: `10'000`
    - *N.B.*: this is multiplied by a factor derived from the available free disk space
      ```shell
      Table 1. Example RateLimitBurst= rate modifications by the available disk space
      ┌──────────────────────┬──────────────────┐
      │ Available Disk Space │ Burst Multiplier │
      ├──────────────────────┼──────────────────┤
      │ <= 1MB               │ 1                │
      ├──────────────────────┼──────────────────┤
      │ <= 16MB              │ 2                │
      ├──────────────────────┼──────────────────┤
      │ <= 256MB             │ 3                │
      ├──────────────────────┼──────────────────┤
      │ <= 4GB               │ 4                │
      ├──────────────────────┼──────────────────┤
      │ <= 64GB              │ 5                │
      ├──────────────────────┼──────────────────┤
      │ <= 1TB               │ 6                │
      └──────────────────────┴──────────────────┘
      ```

## And these two can be overridden for a service unit

`LogRateLimitIntervalSec` and `LogRateLimitBurst` are used for that.

# Interesting behaviour

The manner `journald` handles rate limiting implies a few nuances.

## Nuance 1: a service can outburst its limit

It's possible for a service to log almost twice its burst limit in a very short span if it clusters messages at the end of one window and the start of the next.

<br>

To illustrate this I'll need a small script that generates 2 bursts of messages:<br>
```shell
lab:~$ cat <<EOF > outburst.sh && chmod +x ./outburst.sh
> #!/usr/bin/env bash
> interval="\$1"
> burst="\$2"
> echo "spam_0: start window"
> sleep \$((\$interval - 1))
> for i in \$(seq \$burst); do
>   echo spam_\$i;
> done
> sleep 1
> for i in \$(seq \$burst); do
>   echo spam_\$i;
> done
> sleep \$interval
> echo "spam_last: message to trigger summary"
> EOF
```
So the message stream for `interval=5` and `burst=5` will look like this:
1. "spam_0: start window"
2. sleep for 4 seconds
3. the first burst: `spam_1`, `spam_2`, ..., `spam_5`
4. sleep for 1 second to wait for the current window end
5. the second burst: `spam_1`, ..., `spam_5`
6. sleep for 5 seconds to wait for yet another window end
7. a message to trigger summary

<br>

I'll also need to calculate an approximation of the actual burst limit multiplied by the factor derived from the free space. Let's take the amount of 'free' space available to the persistent system journal from the logs of the `journald` itself:<br>
```shell
lab:~$ journalctl -b -u systemd-journald.service |
> grep System |
> grep -oE "is.*"
is 47.3M, max 1.8G, 1.7G free.
```
Seems like it's somewhere near `1700M`. 

<br>

Now let's calculate the actual burst limit for our `burst=5`. From the table no. 1 above (you can also find it in `man 5 journald.conf | grep -A15 "Table 1"`) we can see that the multiplier starts with 1 and increments by one for each power of 16 (in `M` units). It means that I need to take `log16` of `1700` and add the starting `1`, that will be the factor:<br>
```shell
lab:~$ echo "(l(1700)/l(16) + 1) * 5" | bc -l
18.41414878878133013000
```
Let's round it down to 18.

> **\[!\] UPD:** I was slightly wrong above while trying to derive the formula from the table alone, I've done it with high precision doubles while in reality `journald` uses much more harsh integer arithmetics<br>
> [`systemd(v255):/src/journal/journald-rate-limit.c#L159-L185`](https://github.com/systemd/systemd/blob/v255/src/journal/journald-rate-limit.c#L159-L185):
> ```c
> // my 1.7G becomes 1.7*2^30 bytes, thus k = 30
> k = log2u64(available);
> if (k <= 20)
>   return burst;
> // 5 * (30 - 16) / 4 = 5 * 14 / 4 = 35 / 2 = 17
> burst = (burst * (k-16)) / 4;
> ```
> So the actual burst limit `journald` will apply to us is 17, not 18.

<br>

And here's the proof of concept:<br>
```shell,hl_lines=8 25-26 43-44
lab:~$ sudo systemd-run -u outburst \
> -p LogRateLimitIntervalSec=5 \
> -p LogRateLimitBurst=5 \
> -- ./outburst.sh 5 18
Running as unit: outburst.service; invocation ID: 76ee99a61e2a44378e91fa54f1bb9a0c
lab:~$ journalctl -u outburst --no-pager -o short-monotonic --no-hostname
[  119.646367] systemd[1]: Started outburst.service - /home/lab/./outburst.sh 5 18.
[  119.648844] outburst.sh[1023]: spam_0: start window
[  123.652193] outburst.sh[1023]: spam_1
[  123.652193] outburst.sh[1023]: spam_2
[  123.652193] outburst.sh[1023]: spam_3
[  123.652193] outburst.sh[1023]: spam_4
[  123.652193] outburst.sh[1023]: spam_5
[  123.652193] outburst.sh[1023]: spam_6
[  123.652193] outburst.sh[1023]: spam_7
[  123.652193] outburst.sh[1023]: spam_8
[  123.652193] outburst.sh[1023]: spam_9
[  123.652193] outburst.sh[1023]: spam_10
[  123.652193] outburst.sh[1023]: spam_11
[  123.652193] outburst.sh[1023]: spam_12
[  123.652601] outburst.sh[1023]: spam_13
[  123.652601] outburst.sh[1023]: spam_14
[  123.652601] outburst.sh[1023]: spam_15
[  123.652601] outburst.sh[1023]: spam_16
[  124.654389] systemd-journald[332]: [🡕] Suppressed 2 messages from outburst.service
[  124.654389] outburst.sh[1023]: spam_1
[  124.654389] outburst.sh[1023]: spam_2
[  124.654389] outburst.sh[1023]: spam_3
[  124.654389] outburst.sh[1023]: spam_4
[  124.654389] outburst.sh[1023]: spam_5
[  124.654389] outburst.sh[1023]: spam_6
[  124.654389] outburst.sh[1023]: spam_7
[  124.654389] outburst.sh[1023]: spam_8
[  124.654389] outburst.sh[1023]: spam_9
[  124.654389] outburst.sh[1023]: spam_10
[  124.654389] outburst.sh[1023]: spam_11
[  124.654389] outburst.sh[1023]: spam_12
[  124.654389] outburst.sh[1023]: spam_13
[  124.654389] outburst.sh[1023]: spam_14
[  124.654389] outburst.sh[1023]: spam_15
[  124.654777] outburst.sh[1023]: spam_16
[  124.654777] outburst.sh[1023]: spam_17
[  129.655378] systemd-journald[332]: [🡕] Suppressed 1 messages from outburst.service
[  129.655378] outburst.sh[1023]: spam_last: message to trigger summary
[  129.655882] systemd[1]: outburst.service: Deactivated successfully.
```

As we can see in just **two** seconds (`123->124`) our service successfully burst 34 messages, that's almost twice the actual burst limit (~18).

> **\[!\] UPD:** in a UPD above I've already corrected myself, the actual burst limit was 17, not \~18. That means that our service has indeed burst exactly twice the actual burst limit.

## Nuance 2: a suppressed summary message can be lost

As `journald` lazily emits the summary message regarding suppressed messages, the journal of a service that has just hit the burst limit and went silent since will not have the summary message in it.

```shell
lab:~$ cat <<EOF > single_burst.sh && chmod +x ./single_burst.sh
> #!/usr/bin/env bash
> burst="\$1"
> for i in \$(seq \$burst); do
>   echo spam_\$i;
> done
> EOF
```
Let's run it:
```shell,hl_lines=4
lab:~$ sudo systemd-run -u lost-summary \
> -p LogRateLimitIntervalSec=5 \
> -p LogRateLimitBurst=2 \
> -- ./single_burst.sh 100
Running as unit: lost-summary.service; invocation ID: cd56bbaa472f4f998759de0fea6fe0de
lab:~$ sleep 5
lab:~$ journalctl -u lost-summary --no-pager --no-hostname -o short-monotonic
[ 3138.126356] systemd[1]: Started lost-summary.service - /home/lab/./single_burst.sh 100.
[ 3138.127663] single_burst.sh[1313]: spam_1
[ 3138.127663] single_burst.sh[1313]: spam_2
[ 3138.127663] single_burst.sh[1313]: spam_3
[ 3138.127663] single_burst.sh[1313]: spam_4
[ 3138.127853] single_burst.sh[1313]: spam_5
[ 3138.127853] single_burst.sh[1313]: spam_6
[ 3138.127853] single_burst.sh[1313]: spam_7
[ 3138.128875] systemd[1]: lost-summary.service: Deactivated successfully.
```
See? **No summary!**

<br>

But until we `systemctl restart systemd-journald` we still can trigger this summary, we just need another message:<br>
```shell,hl_lines=4 17-18
lab:~$ sudo systemd-run -u lost-summary \
> -p LogRateLimitIntervalSec=5 \
> -p LogRateLimitBurst=2 \
> -- ./single_burst.sh 1
Running as unit: lost-summary.service; invocation ID: 53d9b963fa1c43928128b0c77c77f905
lab:~$ journalctl -u lost-summary --no-pager --no-hostname -o short-monotonic
[ 3138.126356] systemd[1]: Started lost-summary.service - /home/lab/./single_burst.sh 100.
[ 3138.127663] single_burst.sh[1313]: spam_1
[ 3138.127663] single_burst.sh[1313]: spam_2
[ 3138.127663] single_burst.sh[1313]: spam_3
[ 3138.127663] single_burst.sh[1313]: spam_4
[ 3138.127853] single_burst.sh[1313]: spam_5
[ 3138.127853] single_burst.sh[1313]: spam_6
[ 3138.127853] single_burst.sh[1313]: spam_7
[ 3138.128875] systemd[1]: lost-summary.service: Deactivated successfully.
[ 3331.455106] systemd[1]: Started lost-summary.service - /home/lab/./single_burst.sh 1.
[ 3331.456261] systemd-journald[332]: [🡕] Suppressed 93 messages from lost-summary.service
[ 3331.456261] single_burst.sh[1343]: spam_1
[ 3331.457220] systemd[1]: lost-summary.service: Deactivated successfully.
```
Look at the monotonic timestamps: `[3138]->[3331]`, all this time `journald` has been storing the counter for the suppressed messages.

<br>

For the last demonstration, let's do the same thing but with `systemctl restart systemd-journald` to see whether we'll lose the summary message.

```shell,hl_lines=2-4
lab:~$ sudo systemd-run -u permanently-lost-summary \
> -p LogRateLimitIntervalSec=5 \
> -p LogRateLimitBurst=1 \
> -- ./single_burst.sh 100
Running as unit: permanently-lost-summary.service; invocation ID: 237e351b0208457587b1b8542b48f182
lab:~$ sleep 5
lab:~$ journalctl -u permanently-lost-summary.service -o short-monotonic --no-hostname --no-pager
[ 4238.524797] systemd[1]: Started permanently-lost-summary.service - /home/lab/./single_burst.sh 100.
[ 4238.527455] single_burst.sh[1484]: spam_1
[ 4238.527455] single_burst.sh[1484]: spam_2
[ 4238.527455] single_burst.sh[1484]: spam_3
[ 4238.529579] systemd[1]: permanently-lost-summary.service: Deactivated successfully.
```
No summary as expected, let's restart `journald`:
```shell
lab:~$ sudo systemctl restart systemd-journald
lab:~$ journalctl -u permanently-lost-summary.service -o short-monotonic --no-hostname --no-pager
[ 4238.524797] systemd[1]: Started permanently-lost-summary.service - /home/lab/./single_burst.sh 100.
[ 4238.527455] single_burst.sh[1484]: spam_1
[ 4238.527455] single_burst.sh[1484]: spam_2
[ 4238.527455] single_burst.sh[1484]: spam_3
[ 4238.529579] systemd[1]: permanently-lost-summary.service: Deactivated successfully.
```
This proves that `journald` doesn't flush or dump the suppressed summary messages.
But maybe it stores it somewhere...? Let's check:
```shell
lab:~$ sudo systemd-run -u permanently-lost-summary \
> -p LogRateLimitIntervalSec=5 \
> -p LogRateLimitBurst=1 \
> -- ./single_burst.sh 100
Running as unit: permanently-lost-summary.service; invocation ID: 5d22e3bde918429486990feefc5623a5
lab:~$ journalctl -u permanently-lost-summary.service -o short-monotonic --no-hostname --no-pager
[ 4238.524797] systemd[1]: Started permanently-lost-summary.service - /home/lab/./single_burst.sh 100.
[ 4238.527455] single_burst.sh[1484]: spam_1
[ 4238.527455] single_burst.sh[1484]: spam_2
[ 4238.527455] single_burst.sh[1484]: spam_3
[ 4238.529579] systemd[1]: permanently-lost-summary.service: Deactivated successfully.
[ 4321.417842] systemd[1]: Started permanently-lost-summary.service - /home/lab/./single_burst.sh 100.
[ 4321.421787] single_burst.sh[1541]: spam_1
[ 4321.421787] single_burst.sh[1541]: spam_2
[ 4321.421787] single_burst.sh[1541]: spam_3
[ 4321.422707] systemd[1]: permanently-lost-summary.service: Deactivated successfully.
```
Nope, no summary message. That's it.

> **\[!\] UPD:** there's one more case worth highlighting when `journald` can lose suppressed summary messages much more often than the restart happens.
> As the number of simultaneously maintained rate limit groups in `journald` is finite, it vacuums old groups which leads to lost summary messages.
>
> <br>
>
> Every time a new rate limit group needs to be created `journald` does this vacuuming<br>
> [`systemd(v255):/src/journal/journald-rate-limit.c#L143`](https://github.com/systemd/systemd/blob/v255/src/journal/journald-rate-limit.c#L143):
> ```c
> static JournalRateLimitGroup* journal_ratelimit_group_new(JournalRateLimit *r, const char *id, usec_t interval, usec_t ts) {
>   // omitted code...
>   journal_ratelimit_vacuum(r, ts);
>   LIST_PREPEND(bucket, r->buckets[g->hash % BUCKETS_MAX], g);
>   LIST_PREPEND(lru, r->lru, g);
> ```
>
> [`systemd(v255):/src/journal/journald-rate-limit.c#L115-L123`](https://github.com/systemd/systemd/blob/v255/src/journal/journald-rate-limit.c#L115-L123):
> ```c
> static void journal_ratelimit_vacuum(JournalRateLimit *r, usec_t ts) {
>   assert(r);
>   /* Makes room for at least one new item, but drop all expired items too. */
>   while (r->n_groups >= GROUPS_MAX ||
>         (r->lru_tail && journal_ratelimit_group_expired(r->lru_tail, ts)))
>     journal_ratelimit_group_free(r->lru_tail);
> }
> ```

## Nuance 3: undocumented independent priority windows

Actually, that's an implementation detail. But it's interesting, so let me show it to you first, and then we dive into the source code:<br>
```shell,hl_lines=9
lab:~$ cat burst_different_priorities.sh && chmod +x burst_different_priorities.sh
#!/usr/bin/env bash

burst="$1"
priorities=(2 3 4 6 7)

for priority in "${priorities[@]}"; do
  for i in $(seq $burst); do
    echo "<$priority>spam_${priority}_$i";
  done
done
```
This script is simple, it logs `$burst` number of messages for each of `$priorities`. I use `<PRI>` syslog prefix that `journald` supports (you can read more in my [other post](../journald_distinguishing_kernel_generated_messages_from_userspace_injected)). 

<br>

Below I'll run this script as a service with very low limits for logging.
Pay attention to `LogRateLimit*` settings!<br>
```shell,hl_lines=2-4
lab:~$ sudo systemd-run -u diff-priorities \
> -p LogRateLimitIntervalSec=5 \
> -p LogRateLimitBurst=1 \
> -- ./burst_different_priorities.sh 100
Running as unit: diff-priorities.service; invocation ID: e6bb5f89cee24a10b2898a92bc9d7e95
lab:~$ sleep 5
lab:~$ journalctl -u diff-priorities.service -o short-monotonic --no-hostname --no-pager
[ 9556.317377] systemd[1]: Started diff-priorities.service - /home/lab/./burst_different_priorities.sh 100.
[ 9556.320145] burst_different_priorities.sh[2365]: spam_2_1
[ 9556.320145] burst_different_priorities.sh[2365]: spam_2_2
[ 9556.320145] burst_different_priorities.sh[2365]: spam_2_3
[ 9556.322409] burst_different_priorities.sh[2365]: spam_3_1
[ 9556.322409] burst_different_priorities.sh[2365]: spam_3_2
[ 9556.322409] burst_different_priorities.sh[2365]: spam_3_3
[ 9556.323585] burst_different_priorities.sh[2365]: spam_4_1
[ 9556.323585] burst_different_priorities.sh[2365]: spam_4_2
[ 9556.323585] burst_different_priorities.sh[2365]: spam_4_3
[ 9556.324746] burst_different_priorities.sh[2365]: spam_6_1
[ 9556.324746] burst_different_priorities.sh[2365]: spam_6_2
[ 9556.324746] burst_different_priorities.sh[2365]: spam_6_3
[ 9556.325967] burst_different_priorities.sh[2365]: spam_7_1
[ 9556.325967] burst_different_priorities.sh[2365]: spam_7_2
[ 9556.325967] burst_different_priorities.sh[2365]: spam_7_3
[ 9556.327397] systemd[1]: diff-priorities.service: Deactivated successfully.
```
**Wow!** Seems like `journald` rate limiter has processed these priorities independently!

<br>

How many summarizing messages about suppressed counts will we get?<br>
```shell,hl_lines=4 25 27 29 31 33
lab:~$ sudo systemd-run -u diff-priorities \
> -p LogRateLimitIntervalSec=5 \
> -p LogRateLimitBurst=1 \
> -- ./burst_different_priorities.sh 1
Running as unit: diff-priorities.service; invocation ID: b0d10fd1b6ab46ae8f3c44990a78e8d1
lab:~$ journalctl -u diff-priorities.service -o short-monotonic --no-hostname --no-pager
[ 9556.317377] systemd[1]: Started diff-priorities.service - /home/lab/./burst_different_priorities.sh 100.
[ 9556.320145] burst_different_priorities.sh[2365]: spam_2_1
[ 9556.320145] burst_different_priorities.sh[2365]: spam_2_2
[ 9556.320145] burst_different_priorities.sh[2365]: spam_2_3
[ 9556.322409] burst_different_priorities.sh[2365]: spam_3_1
[ 9556.322409] burst_different_priorities.sh[2365]: spam_3_2
[ 9556.322409] burst_different_priorities.sh[2365]: spam_3_3
[ 9556.323585] burst_different_priorities.sh[2365]: spam_4_1
[ 9556.323585] burst_different_priorities.sh[2365]: spam_4_2
[ 9556.323585] burst_different_priorities.sh[2365]: spam_4_3
[ 9556.324746] burst_different_priorities.sh[2365]: spam_6_1
[ 9556.324746] burst_different_priorities.sh[2365]: spam_6_2
[ 9556.324746] burst_different_priorities.sh[2365]: spam_6_3
[ 9556.325967] burst_different_priorities.sh[2365]: spam_7_1
[ 9556.325967] burst_different_priorities.sh[2365]: spam_7_2
[ 9556.325967] burst_different_priorities.sh[2365]: spam_7_3
[ 9556.327397] systemd[1]: diff-priorities.service: Deactivated successfully.
[ 9638.316956] systemd[1]: Started diff-priorities.service - /home/lab/./burst_different_priorities.sh 1.
[ 9638.319757] systemd-journald[2224]: [🡕] Suppressed 97 messages from diff-priorities.service
[ 9638.319757] burst_different_priorities.sh[2386]: spam_2_1
[ 9638.320255] systemd-journald[2224]: [🡕] Suppressed 97 messages from diff-priorities.service
[ 9638.320255] burst_different_priorities.sh[2386]: spam_3_1
[ 9638.321035] systemd-journald[2224]: [🡕] Suppressed 97 messages from diff-priorities.service
[ 9638.321035] burst_different_priorities.sh[2386]: spam_4_1
[ 9638.321978] systemd-journald[2224]: [🡕] Suppressed 97 messages from diff-priorities.service
[ 9638.321978] burst_different_priorities.sh[2386]: spam_6_1
[ 9638.322871] systemd-journald[2224]: [🡕] Suppressed 97 messages from diff-priorities.service
[ 9638.322871] burst_different_priorities.sh[2386]: spam_7_1
[ 9638.323518] systemd[1]: diff-priorities.service: Deactivated successfully.
```
**Exactly the number of priorities!** This empirically proves that `journald` maintains separate windows for some sets of priorities.

<br>

But to be certain about it, let's check out the source code<br>
[`systemd(v255):/src/journal/journald-rate-limit.c#L18-L27`](https://github.com/systemd/systemd/blob/v255/src/journal/journald-rate-limit.c#L18-L27):
```c
// 👀 So here we see the mapping
// 👀 from a priority to a window (a pool)
static const int priority_map[] = {
    [LOG_EMERG]   = 0,
    [LOG_ALERT]   = 0,
    [LOG_CRIT]    = 0,
    [LOG_ERR]     = 1,
    [LOG_WARNING] = 2,
    [LOG_NOTICE]  = 3,
    [LOG_INFO]    = 3,
    [LOG_DEBUG]   = 4
};
```
And the actual logic of the `journald` rate limiter<br>
[`systemd(v255):/src/journal/journald-rate-limit.c#L229-L255`](https://github.com/systemd/systemd/blob/v255/src/journal/journald-rate-limit.c#L229-L255):
```c,hl_lines=2
// 👀 the mapping! `p` is an independent pool
p = &found->pools[priority_map[priority]];

if (p->begin <= 0) {
    p->suppressed = 0;
    p->num = 1;
    p->begin = ts;
    return 1;
}

if (p->begin + rl_interval < ts) {
    unsigned s;

    s = p->suppressed;
    p->suppressed = 0;
    p->num = 1;
    p->begin = ts;

    return 1 + s;
}

if (p->num < burst) {
    p->num++;
    return 1;
}

p->suppressed++;
return 0;
```

# Resolution

`journald` has a quite simple and nice to use API for rate limiting.
It has its own quirks but most of the time you won't bump into them.

# References
- `man 5 journald.conf` [web version from man7.org](https://man7.org/linux/man-pages/man5/journald.conf.5.html).
- `man 5 systemd.exec` [web version from man7.org](https://man7.org/linux/man-pages/man5/systemd.exec.5.html).
- `systemd v255` source code [GitHub](https://github.com/systemd/systemd/tree/v255).
