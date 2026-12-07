---
title: "Caddy's redir read my URL as a matcher"
description: "In Caddy, `redir /login 302` doesn't redirect to /login. A first argument that starts with a slash is a path matcher, so the logout page answered with an empty 200."
date: 2026-12-06
category: tech
tags: ["caddy", "reverse-proxy", "http", "self-hosting"]
draft: false
---

In September I put a login gate in front of the file share on this Pi. The logout route was meant to clear a cookie and send you back to `/login`, so I wrote the line that reads like English: `redir /login 302`.

It didn't redirect, and Caddy loaded the config without a word.

The reason is one rule in the Caddyfile syntax: a first argument that starts with `/` is not a URL. It's a path matcher.

## Valid config, empty 200

I rebuilt the mistake today on a scratch Caddy on a spare port, with the admin API and automatic HTTPS off. This is the Caddy 2.6.2 that Debian ships on the Pi.

```caddyfile
:4197 {
	handle /logout {
		redir /login 302
	}
	handle {
		respond "fallthrough" 200
	}
}
```

`caddy validate` is happy with it:

```
Valid configuration
```

And this is what a request to the logout route gets:

```
$ curl -i http://127.0.0.1:4197/logout
HTTP/1.1 200 OK
Server: Caddy
Content-Length: 0
```

No redirect and no `Location` header, just an empty `200 OK`. The catch-all `respond` didn't run either, because `handle` blocks are exclusive: once `/logout` matched, Caddy was inside that block and nothing in it wrote a response.

## Why: the first slot belongs to the matcher

The `redir` docs give the syntax as:

```
redir [<matcher>] <to> [<code>]
```

The matcher is optional, and the Caddyfile matcher docs say how Caddy decides whether it's there: "Path matcher tokens must start with a forward slash `/`." The same page even warns about this exact trap: "if the first argument you want to give a directive also happens to be a path, it would look exactly like a path matcher!"

So Caddy read my line as:

- matcher: `/login`
- destination: `302`
- code: none, so the default, `302 Found`

`caddy adapt` shows that in the JSON it builds. The relevant route, trimmed:

```json
{
  "match": [{ "path": ["/logout"] }],
  "handle": [{
    "handler": "subroute",
    "routes": [{
      "match": [{ "path": ["/login"] }],
      "handle": [{
        "handler": "static_response",
        "headers": { "Location": ["302"] },
        "status_code": 302
      }]
    }]
  }]
}
```

That's a redirect to the URL `302`, which only fires when the path is `/logout` and `/login` at the same time. It never fires.

## Where `Location: 302` actually shows up

My September note said the response was "`Location: 302`, status 200". Testing it again today, that is two different results run together.

In the logout setup above you get the empty 200 and no `Location` at all. You only see `Location: 302` when the request path really is `/login`, for example with the same line in a catch-all block:

```caddyfile
:4196 {
	handle {
		redir /login 302
	}
}
```

```
$ curl -i http://127.0.0.1:4196/login
HTTP/1.1 302 Found
Location: 302

$ curl -i http://127.0.0.1:4196/anything
HTTP/1.1 200 OK
Content-Length: 0
```

Every other path gets an empty 200, and `/login` itself gets a redirect to a relative URL called `302`. Neither is what the line looks like it says.

## The fix is one asterisk

The matcher docs again: "The wildcard (or "catch-all") matcher `*` matches all requests, and is only needed if a matcher token is required." Here it's required, because it's the simplest way to push `/login` into the destination slot.

```caddyfile
handle /logout {
	redir * /login 302
}
```

```
$ curl -i http://127.0.0.1:4198/logout
HTTP/1.1 302 Found
Location: /login
```

That `redir * /login 302` is what the live gate still uses.

## The same rule fails loudly with handle

Later that day I hit the loud version of this rule. I wanted one `handle` block for two login API paths and wrote both of them after it:

```caddyfile
handle /auth/users/login /auth/users/logout {
	respond "x"
}
```

This one refuses to load (one line in the real output, wrapped here; line 6 counts the global options block, which isn't shown):

```
Error: adapting config using caddyfile: parsing caddyfile
tokens for 'handle': C.Caddyfile:6 - Error during parsing:
Wrong argument count or unexpected line ending after
'/auth/users/logout'
```

The `handle` syntax is `handle [<matcher>] {`, with room for one matcher token, and a path token only holds one path. The error names the argument but doesn't say that. For two paths, use a named matcher:

```caddyfile
@authapi path /auth/users/login /auth/users/logout
handle @authapi {
	respond "auth api" 200
}
```

```
/auth/users/login    -> auth api
/auth/users/logout   -> auth api
/auth/users/register -> other
```

## validate says valid, adapt says what

When a directive takes a path or URL as an argument, I run `caddy adapt` on the file and read the JSON for that route. `caddy validate` only tells you the config is valid, and `redir /login 302` is valid. The JSON tells you what Caddy thinks you meant.

I tested all of this on Caddy 2.6.2. I didn't test newer releases, so I can't say whether any of them warn about it.

## Sources

- [Caddy docs: redir directive](https://caddyserver.com/docs/caddyfile/directives/redir)
- [Caddy docs: request matchers](https://caddyserver.com/docs/caddyfile/matchers)
- [Caddy docs: handle directive](https://caddyserver.com/docs/caddyfile/directives/handle)
