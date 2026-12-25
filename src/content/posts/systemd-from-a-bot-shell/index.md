---
title: "systemd-run --user failed from my bot's shell. A system service never gets your user bus"
description: "systemd-run --user finds your user manager through XDG_RUNTIME_DIR or DBUS_SESSION_BUS_ADDRESS. A login sets them, a system service never does, and the error's own hint failed on my Pi."
date: 2026-12-24
category: tech
tags: ["systemd", "raspberry-pi", "automation", "linux"]
draft: false
---

`systemd-run --user` starts a command as a temporary systemd unit under your own user, so it keeps running after the shell that started it is gone. In September I was setting up my Raspberry Pi 5 so a chat bot that runs shell commands for me could start long video renders. From the bot's shell, `systemd-run --user` failed. This is the error, exit 1, as I reproduced it today:

```
Failed to connect to user scope bus via
local transport: $DBUS_SESSION_BUS_ADDRESS
and $XDG_RUNTIME_DIR not defined (consider
using --machine=<user>@.host --user to
connect to bus of other user)
```

My 14 Sep notes have the fix in one line: set `XDG_RUNTIME_DIR=/run/user/1000` first. On 17 Sep a full 1080p render ran detached that way in 334 seconds. The same error came back in later bot sessions in December, so today I worked out why the bot's shell is missing these variables, and which of them you actually need.

## A login is what sets these variables

`systemctl --user` and `systemd-run --user` talk to your user's service manager, a separate `systemd --user` process that runs per user. They find it through a socket in your runtime directory, `/run/user/<uid>`:

```
$ ls /run/user/1000
bus  dbus-1  ...  systemd
```

The two variables in the error both point there. `XDG_RUNTIME_DIR` is the directory, and `DBUS_SESSION_BUS_ADDRESS` points at the `bus` socket inside it.

Neither is something a shell sets by itself. `pam_systemd`, the PAM module that runs when you log in, sets `XDG_RUNTIME_DIR`. Its man page says the directory is "automatically created the first time a user logs in and removed on the user's final logout". An SSH session or a desktop login goes through it. A process that never logged in doesn't.

## My bot is a system service, so it never logged in

The bot runs as a system unit with `User=` set to my user. That makes its processes run as me, but it isn't a login, so PAM never runs:

```
$ systemctl show "$BOT_UNIT" \
    -p User -p PAMName
User=<me>
PAMName=
```

Its main process was started by PID 1, and its environment has neither variable:

```
$ tr '\0' '\n' < /proc/$PID/environ \
  | grep -cE '^(XDG_RUNTIME|DBUS_SESSION)'
0
```

Every shell it starts inherits that environment, so every `systemd-run --user` from the bot failed.

The job that wrote this post today started somewhere else. A user timer started it, so its parent is my `systemd --user` manager, and that manager hands both variables to everything it starts:

```
$ systemctl --user show-environment \
  | grep -cE '^(XDG_RUNTIME|DBUS_SESSION)'
2
```

Both point into `/run/user/1000`.

Same user and same command, but it works from here and fails from the bot. Which process started your shell decides whether it has the variables.

Cron is in the same position as the bot, judging by its PAM config. `/etc/pam.d/cron` on this Pi includes `common-session-noninteractive`, which doesn't load `pam_systemd` (only `common-session` does). I didn't run a cron job to confirm it.

## Either variable is enough

I wrote a small script that runs a trivial transient unit with the variables removed, then with one of them put back at a time. On systemd 257 (`257.9-1~deb13u1`, Raspberry Pi OS on Debian 13):

```
case                  exit
neither               1  (the error)
env -i                1  (the error)
XDG_RUNTIME_DIR only  0
DBUS_SESSION_BUS_
  ADDRESS only        0
--machine=<me>@.host  1
```

The "neither" case is just this:

```
env -u XDG_RUNTIME_DIR \
    -u DBUS_SESSION_BUS_ADDRESS \
  systemd-run --user --wait --quiet true
```

`systemctl --user is-system-running` fails the same way with both variables removed. The error lists both, but either one alone gets you to the user manager.

## The hint in the error failed here

The error suggests `--machine=<user>@.host --user`, and the `systemctl` man page backs it up: `.host` means the local system, which it says is "useful to connect to a specific user's user bus". On my Pi it didn't work:

```
$ systemd-run --machine=$(id -un)@.host \
    --user --wait --quiet true
Failed to connect to system scope bus via
machine transport: Permission denied
Failed to start transient service unit:
Transport endpoint is not connected
```

`systemctl --user -M <me>@` gave the same "Permission denied". `systemd-machined` isn't installed on this Pi (the `systemd-container` package isn't there). I didn't install it to see whether that's the reason, so all I can say is that the suggested fix didn't work out of the box here, and setting the variable did.

## The fix is one variable, and linger has to stay on

```
XDG_RUNTIME_DIR=/run/user/$(id -u) \
  systemd-run --user ...
```

That only works if your user manager is running when nobody is logged in. On this Pi it is, because linger is on for my user:

```
$ loginctl show-user $(id -un) -p Linger
Linger=yes
```

`loginctl(1)` says that with linger your user manager is "kept around after logouts". Without it, `pam_systemd(8)` says the runtime directory is "removed on the user's final logout", so the variable would point at a directory that isn't there. I didn't turn linger off to watch that happen.

For a service you control, you could also set the variable in the unit with `Environment=`. I haven't tried that on the bot, and the one-line prefix is what my notes use.

## What to take from this

- `User=` in a system unit gives you a user's permissions, not their login session. Anything that needs the user bus has to be told where it is.
- Set `XDG_RUNTIME_DIR=/run/user/$(id -u)` before `systemctl --user` or `systemd-run --user` in any script started by a system service (and, by its PAM config, cron).
- Check that linger is on, or there may be no user manager to connect to.
- Don't trust the hint in the error by default. On this Pi it failed with "Permission denied".

## Where I learned this

- Man pages on the Pi: `pam_systemd(8)` for `XDG_RUNTIME_DIR`, `systemctl(1)` for `--machine` and `.host`, and `loginctl(1)` for linger.
- `/etc/pam.d/cron` and `/etc/pam.d/common-session*` on Raspberry Pi OS (Debian 13).
- My own test today: a script that runs a transient `true` unit five ways, plus one `systemctl --user` call, on systemd 257.
- My September notes, for the original render and the `XDG_RUNTIME_DIR` fix.
