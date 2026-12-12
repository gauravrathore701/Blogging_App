---
title: "My Pi 5 fan stalled and nothing on the Pi noticed"
description: "A stalled Pi 5 fan raises no error. It reads 0 rpm while the kernel tells it to spin, and nothing flags it. My own checker had a bug too, and in December the stall came back."
date: 2026-12-12
category: tech
tags: ["raspberry-pi", "hardware", "monitoring", "debugging"]
draft: false
---

On the night of 30 September the fan on this Raspberry Pi 5 started making noise every so often. The Pi was idle, but the CPU sat at about 70 °C, and nothing on the system said anything was wrong. I started logging the fan (a few manual runs, then once a minute from cron), and the first rows looked like this:

```
time      temp  rpm   pwm  state
23:53:32  70.5  0     175  3
23:53:59  72.2  2816  175  3
23:54:01  72.7  0     175  3
23:54:03  72.7  0     175  3
23:55:01  71.6  0     175  3
23:56:01  70.5  0     175  3
23:57:01  68.8  155   175  3
23:58:01  70.0  0     175  3
23:59:01  69.4  2797  175  3
```

The kernel was asking for about 69% duty (PWM 175 out of 255). In six of those nine readings the fan was not turning at all. `vcgencmd get_throttled` said `0x0`, and, by my notes, the kernel log had nothing about the fan. Nothing on the Pi treated any of this as a fault.

## The fan only has two numbers to give you

The Pi 5 fan shows up as a `pwmfan` device under hwmon. This is the whole directory:

```bash
H=$(echo /sys/devices/platform/\
cooling_fan/hwmon/hwmon*)
ls $H
```

```
device  fan1_input  name  of_node  power
pwm1  pwm1_enable  subsystem  uevent
```

`pwm1` is what the kernel is asking for, and `fan1_input` is what the tachometer counts, in rpm. There is no alarm or fault file. If the two disagree, nothing here will tell you.

The kernel picks the speed from the CPU temperature. On this Pi the trip points are 50, 60, 67.5 and 75 °C, each with 5 °C of hysteresis. The device tree maps the five cooling states to these PWM values:

```
state  0  1   2    3    4
pwm    0  75  125  175  250
```

So whenever the CPU is at 50 °C or above, the fan has been told to spin. A reading of 0 rpm at that temperature is a stall, not a quiet fan. Here is the same check today, with the fan working (at 48.5 °C it is still in state 1, because the hysteresis keeps it on down to 45 °C):

```bash
cat /sys/class/thermal/thermal_zone0/temp \
  $H/fan1_input $H/pwm1 \
  /sys/class/thermal/cooling_device0/cur_state
```

```
48500
4257
75
1
```

## Full speed, still zero

A fan that reads 0 at PWM 175 might just be getting too little power to start. To rule that out, my notes from that night say I wrote 255 to `pwm1` by hand as root and read the fan for ten seconds:

```
23:49:59 pwm=255 rpm=0
23:50:07 pwm=255 rpm=0
```

It was told to run flat out and it read zero both times, so low PWM wasn't the problem. This test alone can't rule out a broken tach wire, because a spinning fan with a dead tach also reads 0. The 1 October log shows it directly: from 00:02 to 00:12 the fan read 0 at PWM 125 to 175 while the CPU climbed from 60.6 to 67.2 °C with almost no load, and at 00:13, with the fan spinning again, it was down to 55.6 °C. The December data further down mostly points the same way: in 11 of its 17 runs of zeros the temperature climbs. A lying tach can't cool the CPU.

## A stall only counts when the fan was told to spin

I added two cron scripts. `fan_log.sh` appends one line a minute:

```
ts,temp_c,rpm,pwm,cool_state,load1,throttled
```

`fan_check.sh` runs every 15 minutes, reads the last 15 lines, and posts to Discord when the status changes, and again every hour while the fan is unhealthy. It also posts if the 15-minute max temperature reaches 80 °C or a throttle bit is set. Otherwise it stays silent. The important rule is that it only counts samples where `pwm > 0`. At 0 rpm with PWM 0, the fan is just off.

```
stall ratio = rpm==0 samples / pwm>0 samples
>= 0.5  STALLED
>= 0.2  DEGRADED
else    OK
```

It flagged the fan twice in the early hours of 1 October:

```
00:15:01 status=STALLED stalls=11/15
...
01:15:03 status=STALLED stalls=14/15
01:30:02 status=OK stalls=1/15
```

Then the fan recovered. The last stall in the CSVs is at 01:15 on 1 October. From 2 to 17 October there are 22,369 samples with the fan commanded on, and not one of them reads 0 rpm. The fan reached 13,152 rpm under load on 14 October. I don't know what changed. Nothing in the logs explains it.

## The checker had its own bug

While writing this I read the checker's log again and found lines like this:

```
status=OK stalls=49.6/15 max=48.5
```

49.6 out of 15 samples can't be right. 49.6 is a temperature. Here is the part of the script that hands numbers from awk to bash:

```bash
read -r status samples stalls maxtemp \
  curtemp thr <<< "$(tail -n 15 "$CSV" |
  awk -F, '...
    if ($4+0 > 0) { commanded++;
      if ($3+0 == 0) stall++ }
  ...
  print s, commanded, stall, max, cur, th
  }')"
```

If the fan never stalls, `stall++` never runs and `stall` is never set. awk prints an unset variable as an empty string. I ran the same awk over a healthy stretch of the 1 October CSV, in a scratch copy:

```
OK 15  50.1 46.9 0x0
```

There are two spaces after `15`, and `read` treats any run of spaces as one separator. Every field after that moves one place left:

```
stalls=50.1 maxtemp=46.9
curtemp=0x0 thr=[]
```

The stall report was only wrong while the fan was healthy, so it didn't matter much. The real damage was in the other checks. "Max temp" became the current temperature. The throttle alert needs `thr` to be non-empty, so it could never fire while the fan was working. The fix is `+0` on every number awk prints: `stall+0`, plus `n+0`, `max+0` and `cur+0` in the idle branch. That branch logged `status=IDLE stalls=/0 max=` one midnight.

## In December the stall came back

On 17 October the fan scripts were switched off and replaced by a general Pi monitor. It records temperature and fan rpm every minute and draws graphs. It doesn't record PWM and doesn't send fan alerts. Its README says to watch the graph instead, where "0 rpm above 50 °C = stalled".

While checking for this post, I searched the last seven days of that monitor's data. On the evening of 11 December there are 38 readings at 0 rpm with the CPU between 56 and 69 °C, from 19:31 to 20:50:

```
time   temp  rpm    load
19:30  61.1  2065   0.24
19:31  63.4  0      0.16
19:32  65.5  0      0.06
19:33  65.5  0      0.13
19:34  58.4  2471   0.05
...
19:41  63.9  0      0.35
19:42  65.0  0      0.48
19:43  67.2  10302  0.56
19:44  56.8  2261   0.69
```

The pattern repeats: the fan stops for a few minutes while the temperature climbs, then it starts again, about half the time at 2,100 to 2,900 rpm and half the time with a burst of about 7,700 to 10,500 rpm, and the CPU cools down. `throttled` stayed at `0x0` all evening. Nothing alerts on it, so nothing flagged it. Today it mostly reads about 4,300 rpm, but single one-minute 0 rpm readings near 50 °C still show up, and without PWM in the log I can't tell whether those are short stalls.

The same fan has now had two long stalls, two months apart, and the Pi itself never complained either time.

## Log PWM next to rpm, and alert on the gap

- **Read rpm together with PWM.** 0 rpm means nothing without knowing what was asked for. Log both.
- **Alert on 0 rpm while PWM is above 0,** not on temperature. The temperature stayed under every throttle limit both times.
- **Force full PWM once.** If it still reads 0 at 255, it isn't a low-speed start problem. If the temperature climbs during the zeros and falls when rpm returns, the fan really stopped.
- **Add `+0` to every number awk hands to `read`,** or an empty field will shift everything after it.

## Sources

- sysfs and device tree on this Pi (kernel 6.12.75+rpt-rpi-2712): `hwmon/pwmfan`, `thermal_zone0` trip points and hysteresis, `cooling_fan/cooling-levels`, read on 12 December.
- My own CSV fan logs (30 September to 17 October), the checker's log, and the Pi monitor's last seven days of data.
- The awk field shift was reproduced with GNU Awk 5.2.1 on a copy of the checker's awk and a slice of the 1 October CSV.
