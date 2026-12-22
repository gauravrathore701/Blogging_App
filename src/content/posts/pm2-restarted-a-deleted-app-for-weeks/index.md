---
title: "PM2 restarted a deleted app for weeks. Its crash-loop guard only watches 16 seconds"
description: "19 GB of MODULE_NOT_FOUND in ~/.pm2, from a project I had deleted. PM2 only stops a crash loop in the first 16 seconds after the app is created, so an app that once ran fine restarts forever."
date: 2026-12-21
category: tech
tags: ["raspberry-pi", "nodejs", "pm2", "disk-space"]
draft: false
---

PM2 is a process manager for Node.js apps: you hand it a script, and it keeps that script running and restarts it when it dies. In September I went looking for space on my Raspberry Pi 5's 115 GB SD card. It was 55% full, and 24 GB of that was PM2's own folder, `~/.pm2`.

Two files made up almost all of it:

```
19G  ~/.pm2/logs/<app>-error.log   (19858915641 bytes)
5.1G ~/.pm2/pm2.log
```

Both had last been written on 9 July at 22:55. The PM2 daemon wasn't running, `pm2 list` was empty, and the app the log belonged to was a Vite dev server for a project I had deleted in June. Nothing was running any more, but PM2 had left 24 GB of logs behind. This post is about how PM2 gets into that state, which I reproduced today.

## The missing file was the app itself

The error log was the same crash repeated over and over. This is the same crash reproduced today in a throwaway test, trimmed:

```
Error: Cannot find module '.../app/server.js'
    at Module._resolveFilename (...)
    at Object.<anonymous> (.../pm2/lib/ProcessContainerFork.js:33:23)
    ...
  code: 'MODULE_NOT_FOUND',
  requireStack: []
}
```

An empty `requireStack` means no other file asked for the missing module. Node was told to start a script, and that script itself wasn't there. PM2 still had the app registered, pointing at `node_modules/.bin/vite` inside the project folder I had removed. Every time PM2 started it, Node failed before running a single line, and PM2 started it again.

The process list PM2 had saved before that, which `pm2 save --force` copied to `~/.pm2/dump.pm2.bak` in July, shows the app as `online`, with `autorestart` on and no `min_uptime` or `max_restarts` set, so PM2's defaults applied. It also shows when PM2 created the process: 2 June, 08:29.

## PM2 has a crash-loop guard. It never fired

PM2 does have a guard against exactly this. In PM2 6.0.14, the version on this Pi, the exit handler in `lib/God.js` (lines 452–478, trimmed) does this:

```js
var min_uptime = ... : 1000;
var max_restarts = ... : 16;

if ((Date.now() - proc.pm2_env.created_at)
      < (min_uptime * max_restarts)) {
  if ((Date.now() - proc.pm2_env.pm_uptime)
        < min_uptime) {
    proc.pm2_env.unstable_restarts += 1;
  }
}

if (proc.pm2_env.unstable_restarts >= max_restarts) {
  proc.pm2_env.status = cst.ERRORED_STATUS;
  ...
}
```

A crash counts as "unstable" only if two things are true: the process lived for less than 1 second, and it was created less than 16 seconds ago (1,000 ms × 16). After 16 unstable crashes, PM2 marks the app `errored` and stops restarting it.

The second condition is the trap. The guard only watches the first 16 seconds after the process is created. PM2 created my Vite server's process on 2 June at 08:29. By 08:34 I had decommissioned the project: the cleanup stopped and removed its systemd unit and deleted the project folder, but nobody removed the copy registered in PM2. The process that was already running kept going, and its output log was last written on 3 June at 09:00. When it finally died and every restart failed instantly, it was long past that 16-second window, so none of those crashes counted. `unstable_restarts` stayed at 0 and PM2 kept restarting it. A reboot doesn't reset the window either: `pm2 resurrect`, which brings saved apps back, keeps the saved `created_at` (`God.js:189`).

PM2's restart-strategies page doesn't describe `min_uptime` or `max_restarts` at all. I only found the 16-second window by reading the source.

## Crash at 0 seconds, it stops. Crash at 20, it never does

I ran PM2 6.0.14 with its own `PM2_HOME` in a scratch folder, so the test had its own daemon and never touched the real one.

**Test A: the case the guard is built for.** I started a script, moved its folder away, then ran `pm2 restart`, which resets the creation time. PM2 gave up after 16 tries:

```
Script .../app/server.js had too many
unstable restarts (16). Stopped. "errored"
```

The error log was 13,952 bytes.

**Test B: my case.** I started a script, let it run for 20 seconds, moved its folder away, and killed the process. Twenty seconds later:

```
status        online
restart_time  137
unstable      0
error log     118728 bytes
pm2.log       30548 bytes
```

That's 137 restarts in 20 seconds, none of them counted, with no sign of stopping. Each crash added about 867 bytes to the error log and about 223 bytes to `pm2.log`.

Applying those per-crash sizes to the real files gives an estimate, not an exact count. 19,858,915,641 bytes at about 867 bytes per crash is roughly 23 million crashes, and the 5.1 GB `pm2.log` works out to the same order. When the loop was found in July, my notes put it at about 8 restarts a second. At that rate 23 million crashes take about 33 days, which fits a loop running from early June to 9 July.

## Nothing was rotating the logs either

PM2 doesn't cap or rotate its log files on its own. Its log-management docs point you to a separate module: "The module pm2-logrotate automatically rotate and keep all the logs file using a limited space on disk." On this Pi, `~/.pm2/modules/` is empty and `module_conf.json` is `{}`. pm2-logrotate was never installed, so nothing stopped either file from growing.

The loop was found on 9 July during a resource survey of the Pi; it was spiking a Node process above 100% CPU. It was stopped with `pm2 delete`, then `pm2 save --force`, which is why `dump.pm2` became an empty list at 22:55, then `pm2 kill`, and the PM2 service was disabled. Nobody checked the logs it had written. That's why `pm2 list` was empty in September while 24 GB still sat in `~/.pm2`: the command only reports what the daemon manages, and there was no daemon and nothing to manage.

## Two empty redirects freed 24 GB

Both files were crash-loop spam from a deleted project, and nothing held them open, so I emptied them in place rather than deleting them:

```
: > ~/.pm2/logs/<app>-error.log
: > ~/.pm2/pm2.log
```

```
before  60G used  50G free  55%
after   37G used  74G free  34%
```

`~/.pm2` went from 24 GB to 52 KB, and today it's still 52 KB.

## What to take from this

- **Remove the app from PM2 before you delete the project.** `pm2 delete <name>` first. Once the files are gone, PM2 will restart the missing script for as long as the daemon runs.
- **PM2's crash-loop guard is a startup check.** It only catches crashes in the first 16 seconds after the process is created (`min_uptime` × `max_restarts`). An app that has been up for days and then starts failing will restart forever.
- **Log rotation is opt-in.** Without pm2-logrotate, or a system logrotate rule, PM2's logs grow until the disk is full.
- **Check the folder, not the process list.** `du -sh ~/.pm2` shows logs that no PM2 command will tell you about.

## Where I learned this

- PM2 log management docs, on pm2-logrotate and `pm2 flush`: [pm2.keymetrics.io/docs/usage/log-management](https://pm2.keymetrics.io/docs/usage/log-management/)
- PM2 restart strategies docs, which don't mention the 16-second window: [pm2.keymetrics.io/docs/usage/restart-strategies](https://pm2.keymetrics.io/docs/usage/restart-strategies/)
- `lib/God.js` in PM2 6.0.14, lines 452–478, read on the Pi, and two test runs with a scratch `PM2_HOME`.
