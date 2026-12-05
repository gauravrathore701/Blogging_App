---
title: "Old pages after a deploy, and it wasn't Cloudflare"
description: "My site sent no Cache-Control header, so browsers decided for themselves how long to keep each page. I tested what Chromium and Firefox do, and the one-header fix."
date: 2026-12-04
category: tech
tags: ["http", "caching", "caddy", "cloudflare", "self-hosting"]
draft: false
---

You deploy a new version of your site, open it, and the old page is still there. When that happened with this blog, I blamed Cloudflare's cache. "Purge Cloudflare" kept turning up on my to-do list.

Cloudflare wasn't storing the pages at all. My server never told browsers how long they could keep a page, so they picked a time themselves. The longer a page had gone without changing, the longer they kept it.

## Cloudflare wasn't caching my pages

Cloudflare reports what its cache did in a response header. This is the blog's front page today, with the other headers removed:

```
$ curl -sI https://cursedshrine.com/blog/
HTTP/2 200
date: Fri, 04 Dec 2026 04:41:38 GMT
last-modified: Thu, 03 Dec 2026 06:04:53 GMT
cf-cache-status: DYNAMIC
```

`DYNAMIC` means Cloudflare didn't consider the page for caching. That's its default: it doesn't cache HTML unless you set up a rule for it. Purging would have changed nothing.

The useful clue is what's missing. There is no `Cache-Control` header.

## Browsers keep a page for 10% of its age

Without that header, the HTTP standard lets a browser guess. It suggests using a fraction of the time since the page last changed, typically 10%. Chromium and Firefox both do exactly that. This is Chromium's version:

```cpp
lifetimes.freshness = (date_value - last_modified_value.value()) / 10;
```

Until that time runs out, the browser can show its saved copy without asking the server anything. Firefox stops at one week. Chromium's code has no limit.

Here is what that means for my pages today:

- **This blog's front page** changed about 23 hours ago, so a browser can keep it for about 2 hours.
- **My main homepage** last changed 81 days ago, so Chromium can keep it for about 8 days and Firefox for 7.

When I looked into this in October, the blog's pages were 13 days old. Anyone who opened one could have kept seeing that copy for more than a day after a new deploy.

## Links showed the old page, reloading didn't

I ran a local Caddy server with a page marked as 13 days old and no `Cache-Control` header. A script opened it in a browser, replaced the file with a new version, and opened it again in different ways. Chromium 149 and Firefox 149 gave the same results:

- **Clicking a link to the page:** old version
- **Opening the URL directly:** old version
- **Reloading the page:** new version

I also checked the 10% rule with a page that was 200 seconds old, which should be kept for 20 seconds. I replaced it and kept clicking the link:

```
after  9 s   OLD
after 16 s   OLD
after 23 s   NEW
```

The reload result corrects my own notes. In October I wrote that this was why refreshing showed old pages. But a normal reload checks with the server, so the 10% rule can't explain that. It explains old pages that you reach through a link or by opening the URL. I didn't write down which one I had done.

It also makes the problem easy to miss. You reload after a deploy and see the new page, while a returning visitor who clicks a link sees the old one.

## The fix: make browsers check first

Send `Cache-Control: no-cache` with every page. Despite the name, it doesn't turn caching off. The browser can keep its copy but must check with the server before using it.

In the same test with that header, the link and the direct URL both showed the new version. When the page hadn't changed, the server answered `304 Not Modified`, which means "use the copy you have", and didn't send the page again.

In Caddy, for a site built with Astro under `/blog`:

```
@pages not path /blog/_astro/*
header @pages Cache-Control "no-cache"
header /blog/_astro/* Cache-Control "public, max-age=31536000, immutable"
```

The last line covers the CSS and JavaScript files Astro puts in `_astro`. Their names change when their content does, so browsers can safely keep them for a year.

In October I fixed only my preview site, with the stricter `no-store`, which tells browsers not to save the page at all. The live blog still has no header for its pages, as the output above shows. The live site already has the `_astro` line. I've tested the full rule on the local server, but I haven't added the `no-cache` part to the live site yet.

To check your own site, run `curl -sI` on a page. If you see `last-modified` but no `cache-control` or `expires`, browsers are guessing.

## Sources

- [RFC 9111, section 4.2.2](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.2.2) (the 10% suggestion)
- [Chromium's freshness code](https://github.com/chromium/chromium/blob/149.0.7827.102/net/http/http_response_headers.cc) and [Firefox's](https://github.com/mozilla-firefox/firefox/blob/release/netwerk/protocol/http/nsHttpResponseHead.cpp)
- [Cloudflare's default cache behaviour](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)
- [MDN on `Cache-Control`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control)
