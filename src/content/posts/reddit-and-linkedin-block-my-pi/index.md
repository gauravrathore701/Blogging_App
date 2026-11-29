---
title: "Reddit and LinkedIn block my Pi. Here's what each URL returns"
description: "A 200 that is really a challenge page, a 403 on .json, a 429 on RSS, and LinkedIn's made-up 999. I probed both sites from my Pi and from a cloud VM to see what is blocked and what still works."
date: 2026-11-28
category: tech
tags: ["self-hosting", "http", "raspberry-pi", "scraping", "debugging"]
draft: false
---

On 6 November I asked the agent on my Raspberry Pi to read two links for me: a Reddit post and a LinkedIn profile. It couldn't read either one.

Reddit sent back an HTML block page where the agent expected JSON. A headless browser got a page titled "Prove your humanity". LinkedIn answered with status code `999`. The agent's built-in fetch tool did no better:

```
Claude Code is unable to fetch from www.reddit.com
```

```
The server returned HTTP 999 Unknown Status.
```

"Blocked" covers a lot of different responses, though, and some of them look like success. So today I ran the same kind of request against both sites, from two machines, and wrote down exactly what came back.

## The probe: five URLs, two user agents, two machines

The loop asks each URL twice: once with a curl-style user agent (`curl/8`), and once with a normal desktop Chrome user agent. It prints the status code and how many bytes came back. The byte count matters, because a 200 status doesn't tell you what you actually got.

```bash
UA='Mozilla/5.0 (X11; Linux aarch64) '\
'AppleWebKit/537.36 (KHTML, like '\
'Gecko) Chrome/131.0 Safari/537.36'
for u in https://www.reddit.com/r/raspberry_pi/ \
         https://www.reddit.com/r/raspberry_pi/.json \
         https://old.reddit.com/r/raspberry_pi/ \
         https://www.reddit.com/r/raspberry_pi/.rss \
         https://www.linkedin.com/in/williamhgates/; do
  for ua in curl/8 "$UA"; do
    printf '%s %s ' "$u" "${ua:0:6}"
    curl -s -o /dev/null -A "$ua" --max-time 20 \
      -w '%{http_code} %{size_download}\n' "$u"
  done
done
```

From the Pi, which sits on my home broadband connection (trimmed to the path):

```
/r/raspberry_pi/          curl/8 200 8412
/r/raspberry_pi/          Mozill 200 8412
/r/raspberry_pi/.json     curl/8 403 189908
/r/raspberry_pi/.json     Mozill 403 189908
old.reddit /r/raspberry_pi/ curl/8 302 0
old.reddit /r/raspberry_pi/ Mozill 302 0
/r/raspberry_pi/.rss      curl/8 404 266
/r/raspberry_pi/.rss      Mozill 429 0
/in/williamhgates/        curl/8 999 1530
/in/williamhgates/        Mozill 301 0
```

The same script from my Oracle Cloud VM, the Pi's [failover twin](/blog/posts/pi-failover-twin-part-1-a-standby-that-does-nothing/):

```
/r/raspberry_pi/          curl/8 403 190240
/r/raspberry_pi/          Mozill 403 190240
/r/raspberry_pi/.json     curl/8 403 190240
/r/raspberry_pi/.json     Mozill 403 190240
old.reddit /r/raspberry_pi/ curl/8 403 1522
old.reddit /r/raspberry_pi/ Mozill 403 1522
/r/raspberry_pi/.rss      curl/8 404 266
/r/raspberry_pi/.rss      Mozill 429 0
/in/williamhgates/        curl/8 999 1530
/in/williamhgates/        Mozill 301 0
```

I ran it twice on the Pi and got the same numbers both times. Only the RSS line changed later, on reruns. Here is what each line actually means.

## Reddit's 200 is a challenge page, not the subreddit

The 8,412-byte "success" from the Pi is not a subreddit listing. It is a small page whose only job is to make a browser prove it runs JavaScript. It holds a hidden form:

```
<form hidden method="GET" action="/r/raspberry_pi/">
name="js_challenge"
name="jsc_orig_r"
name="jsc_token"
name="solution"
```

A script on the page computes `solution`, fills it in and submits the form by itself. A browser that runs JavaScript does that without being asked. curl doesn't run scripts, so it just gets the page. Changing the user agent made no difference: both requests got the same 8,412 bytes.

So anything that only checks for `200 OK` will happily treat this as the subreddit. The body size, or its `<title>` of plain "Reddit", gives it away.

## The .json route says it outright

Adding `.json` to a Reddit URL used to be the easy way to read a post from a script. From the Pi it now returns 403 with both user agents, and the page says:

```
You've been blocked by network security.
If you think you've been blocked by mistake, file a
ticket below and we'll look into it.
```

The other routes are closed too, each in its own way. old.reddit.com sends a 302 to a login page (`/login/?reason=lor2&dest=...`). The RSS feed returned 404 to curl on the first runs and 429 after that, and the 429 came with Reddit's rate-limit headers:

```
HTTP/2 429
x-ratelimit-used: 1
x-ratelimit-remaining: 0.0
x-ratelimit-reset: 26
```

One request used, nothing left. That budget isn't worth building on.

## The VM gets a flat 403 everywhere

From the cloud VM there's no challenge page and no login redirect. Every Reddit route returns 403, including the front page and old.reddit.com.

Same script, same user agents, two different answers. The only thing that changed is where the request came from. That looks like Reddit judging the address: a home broadband IP gets a challenge it could pass, and a cloud provider's IP gets refused outright. I have only these two vantage points, though, so treat that as a reading of the evidence, not a rule.

## LinkedIn's 999 isn't a real status code

HTTP status codes are three digits from 100 to 599, in five classes (RFC 9110, section 15). `999` is outside that range. It's simply what LinkedIn sends when it decides you're a bot.

Today the user agent was enough to change LinkedIn's mind, but only for some pages. With curl's user agent, a famous public profile returned 999 and 1,530 bytes of cookie-checking JavaScript. With the Chrome user agent, it returned a 301 to the same URL without the trailing slash, and following that gave a 200: 666,903 bytes, with the real profile title.

Then I tried an ordinary profile, my own, with `-L`, using the same Chrome user agent and a Firefox one (profile name replaced):

```
ordinary profile  Firefox  999 1530
ordinary profile  Chrome   999 1530
```

Still 999. On 6 November a Firefox user agent got 999 on that same profile. So faking a browser got me a famous profile and nothing else. The ordinary profile, the kind a script would actually be asked to read, stayed blocked.

## Three fixes I said no to

**Reddit's official API.** It's the proper route, but it's no longer self-serve. Reddit announced a "Responsible Builder Policy" in November 2025, which, according to copies of the announcement, means new API access needs approval first. I can't quote Reddit's own policy page, because it wouldn't load for me either. From the Pi it returned 403 with a Cloudflare "Just a moment..." challenge, and the fetch tool got a 403 too.

**A logged-in cookie from a spare Reddit account.** This would probably work. It also ties a script's behaviour to an account that Reddit can close, and I don't want to maintain that for the odd link.

**A LinkedIn session cookie.** A cookie lifted from my main account would turn every bug in my script into a risk to an account I actually need. That's too much to lose for reading a few profiles.

## The boring fix wins

The answer I settled on on 6 November was the boring one. For a Reddit post, open it on a phone, use Share and Copy text, and paste the text in. For a LinkedIn profile, use LinkedIn's "Save to PDF" and hand over the file. It's manual, it takes seconds, and there's no account at risk.

If you're debugging your own fetcher, check more than the status code:

- **A 200 with a tiny body** (8 KB where you expect hundreds) is probably a challenge page. Check the `<title>`.
- **`999` from LinkedIn** is a bot block, not a server error. Retrying won't help.
- **Run the same request from a second network** before you blame your code. My two machines got different answers to identical requests.
