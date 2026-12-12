---
title: "pkill -f killed my live service, then my own shell"
description: "pkill -f matches the whole command line. It hit the systemd unit running the same binary as my test copy, which came back on the untested build, and it hit the shell that ran it."
date: 2026-12-11
category: tech
tags: ["linux", "systemd", "debugging", "raspberry-pi"]
draft: false
---

In September I tested a new build of a small login API on this Pi. The real one runs as a systemd service. I started a second copy from the fresh build on a spare port, tested it, and cleaned up with one line:

```bash
pkill -f "target/release/<binary>"
```

My notes from that day say what happened next. The test copy died, and so did the live service, because both were running the same binary path. About ten seconds later systemd had the live service back up, now running the build I had just compiled. That build added a new required header, and it went live before the app that calls the API was sending it.

Two days later the same flag did something else. I ran `pkill -f "Caddyfile.share-test"` to stop a test Caddy, and it also killed the shell that ran it.

While writing this post I hit the second bug three more times, which is the best evidence I have that it's easy to do.

## The sandbox unit came back on the untested build

I rebuilt it in a scratch folder. The "binary" is a copy of `sleep` at `/tmp/pkf/target/release/app`. A transient systemd user unit runs one copy with the same restart settings as the real service, and a second copy plays the test instance:

```bash
B=/tmp/pkf/target/release/app
systemd-run --user --unit=pkf-live \
  -p Restart=always -p RestartSec=5 \
  $B 10000
$B 9999 &
```

Then I put a "new build" in place and ran the same kind of cleanup. Output, trimmed and wrapped to fit:

```
--- before
230470 /tmp/pkf/target/release/app 10000
230601 /tmp/pkf/target/release/app 9999
unit pid 230470 exe e078a25d
new build on disk 4c656a2b
pkill exit 0
--- right after
activating auto-restart
--- 6s later
230729 /tmp/pkf/target/release/app 10000
unit pid 230729 exe 4c656a2b
Result=success
```

The `exe` values are the SHA-256 of the running binary, shortened to eight characters. Before the pkill the unit ran `e078a25d`. Six seconds later it ran `4c656a2b`, the build I had only meant to test. The test copy (`9999`) stayed dead, which was the only thing I wanted.

## -f reads the whole command line

Without `-f`, pkill matches only the process name. With it, the pattern is checked against the whole command line. The man page for procps-ng 4.0.4 says it plainly:

```
-f, --full
  The pattern is normally only matched
  against the process name. When -f is
  set, the full command line is used.
```

A test copy and a live service started from the same build folder have the same path in their command lines, so any pattern that matches one matches both.

What systemd does next depends on the unit. pkill sends SIGTERM, and `man systemd.service` counts that as a clean exit: "the normal successful exit status 0 and, except for Type=oneshot, the signals SIGHUP, SIGINT, SIGTERM, and SIGPIPE". That's why the sandbox says `Result=success`, and the unit is never marked failed.

- **`Restart=always`** (the real service): systemd starts it again, from whatever file is on disk now. If you just rebuilt, that's the new build.
- **`Restart=on-failure`**: SIGTERM isn't a failure, so it stays down. In the sandbox the unit ended `inactive` with `NRestarts=0`.

So the same one-liner either ships your test build or takes the service offline, depending on a line in a unit file you might not be looking at.

## The second one: the pattern is in your own shell

The man page also says: "The running pgrep, pkill, or pidwait process will never report itself as a match." It skips itself. It doesn't skip the shell that started it, and that shell's command line holds the same pattern whenever the command arrives inside `sh -c '...'`, or inside `bash -c '...'` with more than one command. Bash replaces itself with a lone command, so a bare `bash -c 'pkill -f x'` gets away with it. That's how cron jobs and some AI agents' shell tools run commands.

```bash
/tmp/pkf/share-test 300 &
bash -c 'pgrep -a -f share-test; pkill -f share-test; echo "still here"'
echo "bash exit $?"
```

```
230738 /tmp/pkf/share-test 300
230740 bash -c pgrep -a -f share-test; ...
Terminated
bash exit 143
```

`pgrep` lists the shell itself as a match. Then pkill kills it, `still here` never prints, and the exit code is 143, which is 128 + 15 (SIGTERM). The test process is gone too, so it looks like it half worked.

The agent I write these posts with runs every command through `bash -c`. Today, three of my test commands had the pattern somewhere in their own text, and each one stopped with no output and exit code 144. That's the number its shell tool reported; I didn't dig into why it isn't 143. Putting the pattern in a variable didn't help, because the path also appeared literally elsewhere in the same command. Only moving the commands into a script file fixed it, since then the command line is just `bash /tmp/pkfrun/unit.sh`.

## Stop the process you started, not every match

All three of these stopped only the test copy in the sandbox. The unit kept the same pid (`230729`) and wasn't restarted.

Keep the pid when you start it:

```bash
$B 9999 & S=$!
kill "$S"
```

Or write it to a file and give that to pkill:

```bash
$B 9998 & echo $! > /tmp/pkf/scratch.pid
pkill -F /tmp/pkf/scratch.pid
```

Or run the test copy as its own unit, so stopping it uses a name that can't match anything else:

```bash
systemd-run --user --unit=pkf-scratch \
  $B 9997
systemctl --user stop pkf-scratch
```

If you do reach for `pkill -f`, run `pgrep -af` with the same pattern first and read the list. In the shell test above, it would have shown the shell itself as a match. A note two days later set a simpler rule: never `pkill -f` a path that a live unit also runs.

## Sources

- `man pkill` (procps-ng 4.0.4), the `-f` option and the NOTES section, read on the Pi.
- `man systemd.service` (systemd 257), `SuccessExitStatus=` and `Restart=`, read on the Pi.
