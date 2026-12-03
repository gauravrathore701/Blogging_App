---
title: "My Pi's cloudflared was 382 days old when Cloudflare said to upgrade. It had two auto-updaters"
description: "Cloudflare's eMudhra advisory said to run cloudflared 2026.10.2 or later. Mine was 2025.11.1. One updater was never enabled, and I can't tell why the other never ran."
date: 2026-12-02
category: tech
tags: ["cloudflare", "cloudflared", "security", "systemd", "raspberry-pi"]
draft: false
---

On 20 October 2026 Cloudflare said that the "private keys associated with eight eMudhra intermediate certificates were compromised", so "an attacker can create a forged certificate for any domain and use it to impersonate servers to intercept or modify traffic." For Cloudflare Tunnel the advice was one line: "Upgrade to 2026.10.2". This blog reaches the internet through a tunnel, so I checked which version my Pi was running.

```
$ cloudflared --version
cloudflared version 2025.11.1 (built 2025-11-07-16:59 UTC)
```

That build was 382 days old when I replaced it on 24 November. In that time Cloudflare had published 32 newer releases. cloudflared has two separate ways to update itself, and neither one did.

## Was the site actually exposed?

The advisory is about certificates that cloudflared might wrongly trust. On this Pi there is one kind of connection where cloudflared checks no certificate at all. All 16 ingress rules in my config send traffic to local services over plain `http://`, and nothing sets a custom CA. So no origin certificate gets checked, and a forged origin certificate had nothing to fool.

The other kind of connection runs from cloudflared out to Cloudflare's edge. The advisory doesn't say whether old cloudflared was at risk on that side, so I can't say either. The release notes don't help: the entry for 2026.10.2 lists a Go version bump, an image bump and a message-buffer fix, and never mentions eMudhra.

So I don't know whether I was exposed. I do know I was a year behind on software that faces the internet, and that I believed it updated itself.

## Updater 1: a timer that was never switched on

The Pi has a systemd timer that is meant to run `cloudflared update` every day:

```
$ systemctl list-unit-files 'cloudflare*'
UNIT FILE                  STATE    PRESET
cloudflare-tunnel.service  enabled  enabled
cloudflared-update.service static   -
cloudflared-update.timer   disabled enabled
```

The timer is `disabled`, and `systemctl show` gives it no last trigger time. Both update files are dated 4 January 2026. Their contents match, line for line, what `cloudflared service install` wrote in version 2025.11.1. When I read that version's source, the reason for `disabled` was plain. The installer enables the tunnel service, but it only starts the timer:

```go
if err := runCommand("systemctl", "enable", cloudflaredService); err != nil {
...
if autoUpdate {
    if err := runCommand("systemctl", "start", cloudflaredUpdateTimer); err != nil {
```

A started timer runs until the next reboot. A timer that was never enabled doesn't come back after it. Cloudflare fixed this in 2026.10.6, released on 29 October. The release notes say "TUN-11048: Randomize and enable the cloudflared update timer", and the new test expects `systemctl enable cloudflared-update.timer`. Installs set up before that fix don't get it, because the fix is in the installer. An existing timer stays the way it was.

Even an enabled timer wouldn't have worked here. This is the whole update service:

```
ExecStart=/bin/bash -c '/usr/local/bin/cloudflared update; code=$?; if [ $code -eq 11 ]; then systemctl restart cloudflared; exit 0; fi; exit $code'
```

It restarts a unit called `cloudflared`, and this Pi has no unit with that name. The tunnel runs from a unit I wrote by hand, `cloudflare-tunnel.service`. So the timer would replace the file on disk, and then the running tunnel would keep using the old version in memory until something else restarted it.

## Updater 2: the built-in one, which I can't explain

My hand-written unit doesn't pass `--no-autoupdate`, so cloudflared's own updater is switched on. The old binary said so in the journal on 23 November:

```
INF Autoupdate frequency is set autoupdateFreq=86400000
```

That's 24 hours, in milliseconds. In the 2025.11.1 source the updater makes a ticker and waits on it before its first check:

```go
ticker := time.NewTicker(a.configurable.freq)
for {
    select {
    case <-ctx.Done():
        return ctx.Err()
    case <-ticker.C:
    }
    updateOutcome := loggedUpdate(a.log, updateOptions{updateDisabled: !a.configurable.enabled})
```

So the first check comes only after 24 hours without a restart, and every restart starts the count again. Under systemd none of the other exclusions apply: it isn't Windows, I installed the GitHub binary rather than a package, and stdout isn't a terminal.

Why it never updated in a whole year, I don't know. A failed check would have logged "update check failed" or "update failed to apply", but this Pi's journal only goes back to 22 November. In the part that's left, the old process ran from 21:52 one evening to 19:33 the next day. That's under 24 hours, so no check was due. Before that, there are no logs to read. I'd rather leave the question open than guess.

## The upgrade took about three seconds

On 24 November I downloaded the arm64 binary for 2026.11.2, checked its sha256 against the release notes, and ran `cloudflared tunnel ingress validate` with it. Then I kept a backup of the old file, swapped the new one in and restarted the unit. The journal, with IDs and addresses removed (times in UTC, 19:33 IST):

```
14:03:05Z INF Initiating graceful shutdown due to signal terminated ...
14:03:05Z INF Tunnel server stopped
14:03:05Z INF Version 2026.11.2 (Checksum 04a7b7f0...c5281)
14:03:05Z INF GOOS: linux, GOVersion: go1.27.4, GoArch: arm64
14:03:06Z INF Registered tunnel connection connIndex=0 ... protocol=quic
14:03:06Z INF Registered tunnel connection connIndex=1 ... protocol=quic
14:03:07Z INF Registered tunnel connection connIndex=2 ... protocol=quic
14:03:08Z INF Registered tunnel connection connIndex=3 ... protocol=quic
```

All four connections came back within three seconds. Each site returned the same status code before and after. It was a much smaller job than a year of putting it off suggests.

## The check I run now

The lesson isn't that cloudflared's updaters are bad. It's that I believed something updated itself and never checked. Now I compare the installed version with the latest GitHub release:

```
$ cloudflared --version
cloudflared version 2026.11.2 (built 2026-11-23-13:03 UTC)
$ curl -sI https://github.com/cloudflare/cloudflared/releases/latest | grep -i '^location'
location: https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2
```

Today they match. The timer is still disabled and still points at a unit that doesn't exist. I haven't fixed it yet, because enabling it as it is would only update the file on disk. It needs its restart line pointed at `cloudflare-tunnel` first. Until that's done, this check is the updater I trust.

## Sources

- [Cloudflare: 8 eMudhra certificates are compromised](https://blog.cloudflare.com/emudhra-certificate-compromise/) (20 Oct 2026)
- [cloudflared RELEASE_NOTES](https://github.com/cloudflare/cloudflared/blob/2026.11.2/RELEASE_NOTES) (2026.10.2 and 2026.10.6 entries)
- [cloudflared 2025.11.1 `linux_service.go`](https://github.com/cloudflare/cloudflared/blob/2025.11.1/cmd/cloudflared/linux_service.go) (the service install templates)
- [cloudflared 2025.11.1 `updater/update.go`](https://github.com/cloudflare/cloudflared/blob/2025.11.1/cmd/cloudflared/updater/update.go) (the built-in updater)
- [Cloudflare docs: Update cloudflared](https://developers.cloudflare.com/tunnel/downloads/update-cloudflared/)
