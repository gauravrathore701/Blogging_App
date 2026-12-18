---
title: "rpi-connect-wayvnc restarted every 5 seconds on my X11 Pi"
description: "Raspberry Pi Connect's WayVNC unit checks for a Wayland socket. On X11 that check always fails, and systemd retries it forever: 16,085 restarts in 23.5 hours. Fixing it did not fix my SD writes."
date: 2026-12-17
category: tech
tags: ["raspberry-pi", "systemd", "linux", "debugging"]
draft: false
---

On 13 September I was checking how much this Raspberry Pi 5 writes to its SD card, and journald came out as the biggest writer. Most of what it was logging came from one systemd user unit, `rpi-connect-wayvnc.service`, the screen-sharing part of Raspberry Pi Connect. It was failing and restarting every 5 seconds, all day:

```
rpi-connect-wayvnc.service: Scheduled restart
  job, restart counter is at 15191.
Failed to start rpi-connect-wayvnc.service -
  WayVNC process used by Raspberry Pi Connect.
```

That day the counter reached 16,085 in 23.5 hours, and the unit made 3,430 of the journal's 3,638 lines per hour, about 94%. This post covers why it loops, the drop-in that stopped it, and one thing I got wrong in September: stopping the loop did not reduce how much journald writes to the card.

## The unit checks for Wayland, and this desktop is X11

The stock unit ships in `/usr/lib/systemd/user/`. These are the lines that matter (rpi-connect 2.10.0, wayvnc 0.9.1):

```ini
[Service]
ExecStartPre=/usr/bin/test -S %t/wayland-0 -o -S %t/wayland-1
Restart=on-failure
RestartSec=5
```

`%t` is the user's runtime directory. WayVNC only works with a Wayland compositor, so the unit first checks for a Wayland socket. This Pi runs the LXDE desktop on X11 (`lxsession -s rpd-x -e LXDE`, session type `x11`), and the runtime directory has no `wayland-*` socket, so the test exits 1 every time.

The systemd docs say what happens next: if an `ExecStartPre=` command fails, "the rest are not executed and the unit is considered failed." `Restart=on-failure` treats that as a failure to retry, so 5 seconds later it starts again.

The start rate limit doesn't catch it either. The defaults here are `StartLimitBurst=5` in `StartLimitIntervalSec=10s`, so more than 5 starts in 10 seconds stops the unit. A 5-second retry only makes 2 starts per 10 seconds, so the limit never trips and the loop runs forever.

## The loop reproduces in 22 seconds

The real unit is fixed now (see below), so today I made a throwaway copy as a transient user unit with the same pre-check and restart settings, let it run for 22 seconds, and then removed it:

```bash
systemd-run --user --unit=loopdemo-a \
  -p Restart=on-failure -p RestartSec=5 \
  -p 'ExecStartPre=/usr/bin/test -S %t/wayland-0 -o -S %t/wayland-1' \
  /bin/sleep infinity
```

(systemd-run passes `%t` through literally, so this test fails on any machine. On this X11 Pi that matches the real unit.)

One cycle in the journal looks like this:

```
10:01:41.304 loopdemo-a.service: Scheduled
  restart job, restart counter is at 1.
10:01:41.307 Starting loopdemo-a.service ...
10:01:41.345 loopdemo-a.service: Control
  process exited, code=exited, status=1/FAILURE
10:01:41.345 loopdemo-a.service: Failed with
  result 'exit-code'.
10:01:41.345 Failed to start loopdemo-a.service
```

After 22 seconds `systemctl --user show` reported `NRestarts=4` and `SubState=auto-restart`. Each cycle takes about 5.2 seconds (the 5-second wait plus about 0.2 s of systemd scheduling; the failed start itself is ~40 ms) and writes 5 journal lines. That works out to about 690 cycles and 3,450 lines an hour, or about 16,200 restarts in 23.5 hours. September's 3,430 lines an hour and 16,085 restarts are within 1% of that.

## A Condition skips the unit instead of failing it

Turning screen sharing off in Raspberry Pi Connect didn't help. My notes from that day say `rpi-connect vnc off` did not stop the loop: the counter went from 16,075 to 16,081 in the next 30 seconds. I haven't re-tested that.

What worked was a user drop-in that moves the same check from `ExecStartPre=` into `[Unit]` conditions:

```ini
# ~/.config/systemd/user/
#   rpi-connect-wayvnc.service.d/
#   skip-without-wayland.conf
[Unit]
ConditionPathExists=|%t/wayland-0
ConditionPathExists=|%t/wayland-1

[Service]
ExecStartPre=
```

The `|` makes each line a "triggering" condition: the unit starts if at least one of them is true, which is the same "either socket exists" check as the `test -o`. The empty `ExecStartPre=` clears the stock pre-check. The difference is how systemd treats a false result. A failed condition skips the unit, and the docs say failing conditions "will not result in the unit being moved into the "failed" state", so `Restart=on-failure` never fires. On a Wayland desktop the conditions pass and the unit starts as before.

Every boot still in the journal (8 December onward) shows it skipped. On today's boot the real unit shows:

```
ActiveState=inactive
ConditionResult=no
NRestarts=0
```

The journal has one line per boot for it, like this one from 13 December:

```
rpi-connect-wayvnc.service - WayVNC process
  used by Raspberry Pi Connect was skipped
  because no trigger condition checks were met.
```

A transient copy with the same two conditions did the same today: `ConditionResult=no`, `NRestarts=0` and that same "skipped" line. One catch if you test it that way: `systemd-run -p` doesn't expand `%t` ("Path in condition ConditionPathExists is not absolute"), so the transient copy needs the full runtime path. The drop-in file expands `%t` normally.

Run `systemctl --user daemon-reload` after adding the drop-in. To undo it, delete the `.d` directory and reload again.

## The loop was most of the lines, not most of the writes

In September I measured journald at about 67% of the card's writes (5,268 MiB of 7.64 GiB in about 23 hours, from per-process `write_bytes`), saw that the loop made 94% of the log lines, and treated the loop as the cause of the SD wear. Today's numbers say that was wrong.

This boot started on 13 December, 3.52 days ago, and the loop has been gone the whole time:

```
journald write_bytes  19,628,802,048 B
  = 5.19 GiB/day   (Sept: ~5.37 GiB/day)
card sectors written  93,453,068 x 512 B
  = 12.65 GiB/day
journald share        41%
journal lines now     2,061 per hour
```

Journald writes about as much per day as it did with the loop running. The lines dropped from 3,638 an hour to 2,061, but the bytes did not drop with them. Journald's share of the card fell from about 67% to 41% only because everything else is writing more on this boot. My September note had already flagged that the volume didn't add up ("Unproven: why ~260 KiB/h of text becomes ~150 MiB/h"). That figure was a 5-minute sample; the since-boot average was about 229 MiB an hour. Today it's about 220 MiB an hour for 2,061 lines. I don't know yet where those bytes come from. `write_bytes` is also only an approximate per-process count, so treat the split as rough.

The fix still helped in one way. Journald here is capped at 200M with a two-week retention. My September notes say that with the loop running, the oldest entry left was from 11 September, only two days back. Today the journal is at 193.5M and goes back to 8 December, so it keeps about a week more history.

## What to take from this

- If a `systemctl status` shows a user unit at a restart counter in the thousands, look at its `ExecStartPre=`. A pre-check that is false by design turns `Restart=on-failure` into an endless loop, and a 5-second retry never trips the default start limit.
- For "only run on this kind of system" checks, `Condition...=` is the right tool: a false condition skips the unit cleanly. `|` gives you OR between conditions.
- Fix it with a drop-in, not by editing `/usr/lib/systemd/user/`, so package updates don't overwrite the fix.
- Don't assume the noisiest unit is the biggest writer. Measure the bytes again after the fix. Mine didn't move.

## Where I learned this

- My own history note from 13 September 2026, with the SD-write measurements, and my notes from the fix that day.
- Today's tests on this Raspberry Pi 5: systemd 257, rpi-connect 2.10.0, wayvnc 0.9.1, two transient user units (removed after the test).
- systemd docs, [systemd.unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html): conditions, the `|` trigger prefix, and `StartLimitBurst=`.
- systemd docs, [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html): `ExecStartPre=` and `Restart=`.
