---
title: "Linux 7.3 is out. My Pi was stuck on a kernel Raspberry Pi had already left"
description: "I checked how far my Pi 5 was behind Linux 7.3. Wrong question. Raspberry Pi moved to kernel 6.18 in June, and my Pi sat on 6.12: no full-upgrade since April, and plain apt upgrade skips the kernel."
date: 2026-11-30
category: tech
tags: ["raspberry-pi", "linux", "kernel", "apt", "self-hosting"]
draft: false
---

Linux 7.3 came out on 18 October. I wanted to know how far behind it my Raspberry Pi 5 was, so I checked.

It turned out that wasn't the right question. A Pi doesn't run the mainline kernel; it runs Raspberry Pi's own build. And Raspberry Pi had already moved its kernel from 6.12 to 6.18. My Pi was still on 6.12, because I hadn't run a full upgrade since April, and plain `apt upgrade` skips the kernel anyway.

## Upstream is on 7.3, and a Pi doesn't care much

Here is what kernel.org lists today:

```text
mainline   7.4-rc5    2026-11-29
stable     7.3.7      2026-11-30
longterm   6.18.66    2026-11-30
longterm   6.12.120   2026-11-30
```

The 7.3 release itself was undramatic. Linus Torvalds' announcement, [as LWN posted it](https://lwn.net/Articles/1101143/):

> so as expected the final 7.3 is out, and thus tomorrow the merge window for 7.4 opens.

7.3 isn't a long-term release. The [kernel.org longterm table](https://www.kernel.org/category/releases.html) lists both 6.12 and 6.18, and gives each a projected end of life of December 2028. So being on 6.12 isn't a problem in itself. The branch is still maintained upstream.

What matters for a Pi is the kernel Raspberry Pi builds and ships through apt. Mainline 7.3 won't reach a Pi until Raspberry Pi packages it.

## A newer kernel was sitting in apt

```text
$ uname -r
6.12.75+rpt-rpi-2712
```

And here is what apt would install:

```text
$ apt-cache policy linux-image-rpi-2712
linux-image-rpi-2712:
  Installed: 1:6.12.75-1+rpt1
  Candidate: 1:6.18.60-1+rpt1
```

The package lists were current (last refreshed the evening before). I listed every Pi 5 kernel image in Raspberry Pi's archive:

```text
6.12.25  6.12.34  6.12.47  6.12.62  6.12.75
6.18.29  6.18.33  6.18.34  6.18.39  6.18.50
6.18.60
```

6.12.75 is the last 6.12 Raspberry Pi ships. After it, there are six 6.18 releases. Upstream 6.12 has moved on to 6.12.120, but none of those point releases are in Raspberry Pi's archive. On this branch I'm stuck at 6.12.75.

Raspberry Pi's [OS release notes](https://downloads.raspberrypi.com/raspios_arm64/release_notes.txt) show when the switch happened:

```text
2026-04-13  Linux kernel 6.12.75
2026-06-18  Linux kernel 6.18.34
2026-10-06  Linux kernel 6.18.50
2026-11-30  Linux kernel 6.18.60
```

New installs have had 6.18 since June. A Raspberry Pi engineer [announced the move on the forums](https://forums.raspberrypi.com/viewtopic.php?t=394580) in December 2025, and the post was later updated: "Note: this is now complete. 6.18 kernel is now available from apt."

## Plain `apt upgrade` would keep the kernel back

I ran the upgrade as a dry run with `-s`, which simulates and changes nothing:

```text
$ apt-get -s upgrade
The following packages have been kept back:
  ... linux-headers-rpi-2712
  linux-headers-rpi-v8 linux-image-rpi-2712
  linux-image-rpi-v8 ...
```

The list also included libcamera, pipewire, vlc and rpi-eeprom. apt holds a package back when upgrading it would mean installing new packages or removing old ones. The 6.18 kernel arrives as a new package, `linux-image-6.18.60+rpt-rpi-2712`, so plain `upgrade` won't take it.

Raspberry Pi's [update docs](https://www.raspberrypi.com/documentation/computers/os.html) say this up front:

> Because Raspberry Pi OS changes package dependencies more often that [sic] Debian, we recommend that you use `full-upgrade` instead of the standard `upgrade`

I knew that rule. But I hadn't run any upgrade in months. The apt history shows when I last did:

```text
$ zgrep -h -B1 'full-upgrade' \
    /var/log/apt/history.log*
Start-Date: 2026-04-19  10:55:26
Commandline: apt full-upgrade
```

That was 19 April. It's the run that moved me from 6.12.47 to 6.12.75. After that I only installed specific packages.

I also assumed something was running updates for me, because `apt-daily-upgrade.timer` fires every morning. It ran at 06:07 today. But that timer only installs upgrades if the `unattended-upgrades` package is present, and on this Pi it isn't:

```text
$ dpkg-query -W unattended-upgrades
dpkg-query: no packages found matching
  unattended-upgrades
```

So the timer runs every day and installs nothing.

## A full-upgrade has 480 packages waiting

Same thing, as a dry run:

```text
$ apt-get -s full-upgrade | grep upgraded,
480 upgraded, 40 newly installed,
2 to remove and 0 not upgraded.
```

The two removals are `libcamera0.7` and `pcmanfm`. libcamera0.7 makes way for 0.8, and pcmanfm for Raspberry Pi's `pcmanfm-pi`. It's still worth reading the removal list before you hit yes. Of those 480 upgrades, 112 come from Debian's security suite, including `apt`, `curl` and `util-linux`. So the kernel isn't even the biggest thing I'm behind on.

I haven't run the full-upgrade for this post. It needs a reboot, and this Pi serves several sites, so I'll do it in a window when I can watch it come back up. Then I'll check `uname -r` again.

## Why I'm not chasing 7.x with `rpi-update`

If you search "newer kernel Raspberry Pi", you'll find `rpi-update`. It's installed on this Pi. The docs are blunt about it:

> WARNING: Pre-release firmware isn't guaranteed to work and can introduce instability, rendering your system unreliable or unbootable.

> `rpi-update` is intended for use by developers and engineers for testing, development, and specific bug fixes. In most cases, you don't need to use `rpi-update`, and you should only do so if recommended by a Raspberry Pi engineer; for routine updates, we strongly recommend using APT instead

On a Pi 4 or 5 it also updates the EEPROM bootloader, according to the same page. And the forum post adds that "rpi-update kernels don't support regenerating initramfs." That only bites if you need kernel modules to boot. This Pi doesn't, but between the warning and the EEPROM flash, I'm not using it on a box that hosts my sites. The only upgrade path I need is the one I'd stopped using.

## Five commands to check your own Pi

```text
# 0. Refresh package lists
sudo apt update

# 1. What's running
uname -r

# 2. What apt would install
apt-cache policy linux-image-rpi-2712

# 3. Is the kernel being kept back?
apt-get -s upgrade \
  | sed -n '/kept back/,/^[^ ]/p' \
  | grep -o 'linux-image[^ ]*'

# 4. When did you last full-upgrade?
zgrep -hE -B1 'full-upgrade|dist-upgrade' \
  /var/log/apt/history.log*
```

On 64-bit Raspberry Pi OS on an older model, like a Pi 4, the package is `linux-image-rpi-v8`. If step 3 lists your kernel, your updates have been skipping it. Run `sudo apt full-upgrade`, read the removal list, and reboot.

Linux 7.3 was never the thing to worry about. I was behind Raspberry Pi's own kernel, and I hadn't noticed.
