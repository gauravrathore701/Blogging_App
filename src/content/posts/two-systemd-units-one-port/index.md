---
title: "Two systemd units served one port on my Pi, and neither of them complained"
description: "Two enabled units start the same Caddy config on my Pi, and both bind one port. Caddy sets SO_REUSEPORT, so Linux shares it between them and logs no error."
date: 2026-12-29
category: tech
tags: ["raspberry-pi", "systemd", "caddy", "linux"]
draft: false
---

My Pi runs a small private file share: a Caddy server, kept on loopback, reached only through the tunnel. Today two systemd units on the Pi both start that same Caddy config, and both processes are listening on the same port right now. Neither unit has logged an error, and `systemctl` shows both as green. Normally a second server on a port that is already taken dies with "address already in use". Here it doesn't, because Caddy asks the kernel to share the port, and Linux splits connections between the two processes.

The outputs below are from 29 December. I renamed the two units `share-old` and `share-new` and replaced the port with `PORT`. I also trimmed the output to the useful columns and cut the hostname from a unit description, and reordered the unit list. Everything else is as printed.

## Both units are green, and the port has two owners

Listing the Caddy units looks fine. There is the main Caddy that serves this blog, and the share's unit:

```
$ systemctl list-units --all '*caddy*'
caddy.service      loaded active running Caddy
share-new.service  loaded active running Caddy — file browser
```

The other unit doesn't contain "caddy" in its name, so that glob never shows it. Asking the kernel who owns the port shows two processes:

```
$ ss -ltnp | grep PORT
127.0.0.1:PORT users:(("caddy",pid=1356,fd=3))
127.0.0.1:PORT users:(("caddy",pid=1359,fd=3))
```

Each process's cgroup says which unit started it:

```
$ cat /proc/1356/cgroup
0::/system.slice/share-old.service
$ cat /proc/1359/cgroup
0::/system.slice/share-new.service
```

Both units run the same command as the same user, `caddy run --config <the share's Caddyfile> --adapter caddyfile`. Both are enabled. The journal on this Pi only goes back to 27 December. It holds three boots. On the two whose start it covers, both units logged "Started" in the same second. `systemctl show share-new` gives `NRestarts=0`, so nothing was crash-looping either.

## The second unit came two weeks after the first

The unit files' dates tell part of it. `share-old` was written on 13 September, when the share was first set up. `share-new` was written on 27 September, with a header comment saying the share "used to be a hand-started foreground process and so never survived a reboot". By then `share-old` had been enabled for two weeks. I have no record of why the second unit was written while the first one existed.

## Caddy asks the kernel to share the port

A TCP port normally takes one listener. The second `bind()` fails with `EADDRINUSE`. There is an exception, though. The `SO_REUSEPORT` socket option, in Linux since 3.9, lets several sockets bind the same address, and this is how [`man 7 socket`](https://man7.org/linux/man-pages/man7/socket.7.html) describes it:

> Permits multiple AF_INET or AF_INET6 sockets to be bound to an identical socket address. This option must be set on each socket (including the first socket) prior to calling bind(2) on the socket. To prevent port hijacking, all of the processes binding to the same address must have the same effective UID.

For TCP, the kernel then spreads incoming connections across the sockets in the group.

Caddy turns this on for every listener it opens. In Caddy v2.6.2's [`listen_unix.go`](https://github.com/caddyserver/caddy/blob/v2.6.2/listen_unix.go) (the version installed here is Debian's 2.6.2), the listen config gets a control function that ends in `reusePort`, which does this (trimmed):

```go
// reusePort sets SO_REUSEPORT. Ineffective for unix sockets.
...
unix.SetsockoptInt(int(descriptor), unix.SOL_SOCKET,
    unix.SO_REUSEPORT, 1)
```

Caddy does this so that a config reload can open new listeners while the old ones are still running, with no gap. It also means that two separate Caddy processes started by the same user can both bind one address, and neither of them sees a problem. Both share units run as my user. The main Caddy runs as the `caddy` user, so going by the man page it couldn't join their group.

## Two test Caddys split 100 requests 53 to 47

I didn't want to experiment on the real share, so I reproduced it with two throwaway Caddy configs on a test port. They were identical except for what each one answers:

```
{
	admin off
	auto_https off
}
:18099 {
	bind 127.0.0.1
	respond "old\n"
}
```

The second file said `new` instead of `old`. I started both, one after the other. Neither log had an error, only the usual warnings that the admin endpoint and automatic HTTPS are off. Then I sent 100 requests, each one a fresh `curl` and so a new connection. Caddy printed the `\n` literally, so `sed` strips it before counting:

```
$ for i in $(seq 100); do
    curl -s http://127.0.0.1:18099/; echo
  done | sed 's/\\n//' | sort | uniq -c
     47 new
     53 old
```

A plain socket that doesn't set the option is refused, as you'd expect:

```
$ python3 -c "
import socket; s = socket.socket()
try: s.bind(('127.0.0.1', 18099)); print('plain bind ok')
except OSError as e: print('plain bind:', e)"
plain bind: [Errno 98] Address already in use
```

After I killed the `new` process, all 20 of the next 20 requests got `old`, with no errors.

## It breaks on the day the config changes

On the Pi, both processes read the same file, so every request gets the same answer, whichever process takes it. That is why nothing looked wrong. The trouble starts on the day the config changes. I'd edit the Caddyfile and restart `share-new`, the unit I think of as the share. `share-old` would still be running the old config. Going by the test, some requests would then get the old behaviour and some the new, with no error. I haven't triggered this on the real share. It's what the test shows two configs on one port doing.

`systemctl status` isn't lying here. Each unit reports its own process correctly. Neither unit knows the other exists, and nothing in systemd checks whether two units have taken the same port.

## Two commands find a duplicate

Count the listeners on each port. Any address that shows up more than once has more than one process behind it:

```
ss -ltnpH | awk '{print $4}' | sort | uniq -d
```

For each pid on a repeated address, `/proc/<pid>/cgroup` names the unit that started it, as above. Comparing `ExecStart` across your unit files catches the same thing before boot:

```
grep -h '^ExecStart=' /etc/systemd/system/*.service \
  | sort | uniq -d
```

On my Pi the first command finds exactly one repeated address, the share. The second finds the share's Caddy line and one false alarm: two different apps whose units both run `node server.js`, each from its own `WorkingDirectory`. A server that opens one listener per worker on purpose, such as nginx with `reuseport`, would repeat in the first one too. So treat a match from either as a lead to check, not proof of a duplicate.

## The fix is one disable away

Both units are still enabled as I write this. The fix is to disable one of them, and the test shows that stopping one of them leaves the other serving, so it shouldn't cause an outage. I haven't done it as part of this post.

**What I don't know:**

- Why the second unit was written while the first was enabled.
- Whether `share-old` was actually running in September, before the journal I have starts.
- The same-UID rule. I took it from the man page and didn't test it.
