---
title: "An old systemd line overrode my .env for 60 days"
description: "MongoDB said 'Command insert requires authentication' even though I'd put the login in .env. dotenv never replaces a variable that already exists, and systemd had set it first."
date: 2026-12-03
category: tech
tags: ["systemd", "dotenv", "mongodb", "rust", "debugging"]
draft: false
---

On 13 September a small Rust service on my Pi couldn't save anything to MongoDB. Every insert came back as a 500, with this error in the log:

```
Command insert requires authentication
```

The service has a `.env` file, and I had put a username and password in it in July. The service never used them. An old line in its systemd unit had already set the same variable, without a login, and the `.env` loader doesn't replace variables that already exist.

## The old line was there before the password

This is the end of the unit's `[Service]` section, from the backup I took before fixing it:

```ini
Environment=RUST_LOG=info
TimeoutStartSec=60
# Add your env vars if needed:
Environment=MONGODB_URI=mongodb://localhost:27017
```

That line was fine while MongoDB had no login. On 15 July I created a user for this service, turned authentication on, put the new connection string in `.env` and restarted the service. I didn't touch the unit.

The service loads `.env` with one line, `dotenv::dotenv().ok();`. This is what the crate (version 0.15.0) does with each entry in the file:

```rust
if env::var(&key).is_err() {
    env::set_var(&key, value);
}
```

It sets the variable only if it's missing. systemd had put `MONGODB_URI` in the environment before the program started, so the value from `.env` was skipped. Nothing gets logged when that happens.

## Reproducing it: healthy service, failing inserts

The logs from September are gone, so today I reproduced the bug. I ran the same compiled binary, built in January, against a throwaway MongoDB with authentication on. Both runs had the same valid `.env`. The only difference was the variable from the old unit.

With `MONGODB_URI=mongodb://localhost:27017` already set:

```
GET / -> 200
POST /save/subscriber -> 500

Error saving subscriber: Error { kind: Command(CommandError { code: 13, code_name: "Unauthorized", message: "Command insert requires authentication", ...
```

Without it:

```
GET / -> 200
POST /save/subscriber -> 201

Subscriber saved successfully
```

In both runs the service starts and its front page returns 200. It builds a database client at startup but doesn't run a query, so a missing login causes no error until the first insert.

## Why I didn't notice for 60 days

My notes from 15 July say I checked the service after the change: it was active, it had reconnected, and it "reads 8 subscribers". But this service has no route that reads subscribers. It can only save them. So wherever that 8 came from, it didn't come through the service, and it couldn't show which login the service was using.

As far as my notes show, nobody else was using it either. The API route in front of the service was broken in a different way and had no callers. The collection had 8 documents in July and 8 in September, so I have no sign that any data was lost.

One test insert through the service in July would have caught it.

## How to see which value came from outside

On Linux, `/proc/<pid>/environ` shows the environment a process was started with. Variables that dotenv adds later don't appear there. That makes it a good test. This is from the failing run above, where the service was process 1 in its container:

```
$ cat /proc/1/environ | tr '\0' '\n' | grep MONGODB_URI
MONGODB_URI=mongodb://localhost:27017
```

If the variable shows up, something outside the program set it, and dotenv will skip its own copy. After the fix below it shows up too, because systemd reads the file. In my second run, where `.env` was in charge, the same search found nothing. For a service running as another user you need `sudo`. Be careful where you paste the output, because it can contain passwords.

For a systemd service, `systemctl cat <unit>` then shows you the line responsible.

## The fix: let systemd read the file

I deleted the `Environment=` line and pointed systemd at the `.env` file instead:

```ini
EnvironmentFile=/path/to/service/.env
```

Now there is one place to change the value. This also protects against the same mistake, because `EnvironmentFile=` beats `Environment=`. The systemd manual says "Settings from these files override settings made with Environment=", and the order of the lines doesn't matter. I tried both, with a file containing `DEMO=from-file`:

```
$ systemd-run --user --wait --pipe --collect -q \
    -p Environment=DEMO=from-unit \
    -p EnvironmentFile=/tmp/envtest/demo.env printenv DEMO
from-file
$ systemd-run --user --wait --pipe --collect -q \
    -p EnvironmentFile=/tmp/envtest/demo.env \
    -p Environment=DEMO=from-unit printenv DEMO
from-file
```

I changed one more thing during the fix: I rewrote the connection string in `.env` and didn't keep a copy of the old file. So I can't prove the old login was correct. My July notes only say that I put it there.

## The catch: systemd reads .env files differently

A `.env` file that works with dotenv can give different values through `EnvironmentFile=`. I gave both the same file:

```
A=plain # note
B="quoted" # note
export C=exported
D=pa$USER
```

- **Comment after a value:** dotenv gives `plain`. systemd gives `plain # note`.
- **Comment after a quoted value:** dotenv gives `quoted`. systemd gives `quoted# note`.
- **`export` in front:** dotenv accepts it. systemd drops the line and logs "Ignoring invalid environment assignment".
- **A `$` in the value:** this version of dotenv replaces `$USER` with my username. systemd keeps `pa$USER` as it is.

So before switching, put comments on their own lines, remove any `export`, and check any password with a `$` in it.

## Python and Node do the same

This isn't only a Rust problem. I set `DEMO=from-unit` first and then loaded the same file:

```
load_dotenv()              from-unit
load_dotenv(override=True) from-file
node --env-file=demo.env   from-unit
```

The first two lines are Python's `python-dotenv`, and the last is Node's built-in `--env-file`. Both keep the existing value by default, and that's a sensible default: it lets you override a file for one run from the command line. In Rust, the `dotenv` crate is now listed as unmaintained, and the suggested alternative, `dotenvy`, has a `dotenv_override()` function for the opposite behaviour.

The default only hurts when you forget that something else sets the variable. If a `.env` change seems to do nothing, look at the process's environment before you doubt the password.

## Sources

- [systemd.exec manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) (`Environment=` and `EnvironmentFile=`)
- [The Rust `dotenv` crate](https://github.com/dotenv-rs/dotenv) and [its unmaintained notice](https://rustsec.org/advisories/RUSTSEC-2021-0141.html)
- [`dotenvy` documentation](https://docs.rs/dotenvy/latest/dotenvy/)
- [python-dotenv](https://github.com/theskumar/python-dotenv)
- [Node.js command-line options](https://nodejs.org/api/cli.html) (`--env-file`)
