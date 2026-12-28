---
title: "My zod honeypot answered bots with an error that gave the trap away"
description: "Validating a hidden honeypot field with z.string().max(0) made a filled honeypot return 400 \"Too big: expected string to have <=0 characters\". The route should decide instead."
date: 2026-12-27
category: tech
tags: ["zod", "nextjs", "typescript", "spam"]
draft: false
---

A honeypot is a form field that people never see, so if it comes back filled in, a script sent the form. In October I built a contact form for a friend's small marketing site (Next.js, with zod 4 checking the request body) and added a hidden `website` field as a honeypot. In my first version the honeypot rule lived in the zod schema, and it was `max(0)`, which gave the trap away:

```ts
website: z.string().max(0),
```

It would have caught bots, but the answer it sent back would have told them so. My note from that night says the 400 "told the bot exactly which field tripped it". I don't have the October response itself. What I can show is what today's route would send for it, using the zod version the project has installed now (4.6.5). The route returns the first zod issue's message with a 400, so the reply comes out as:

```
400 {"ok":false,
     "error":"Too big: expected string
       to have <=0 characters"}
```

## Why that answer gives the trap away

In this rebuilt reply the field name isn't there, because today's route only sends `issues[0].message`, not the issue's `path`. Even without the name, it gives the game away in three ways:

- **It's an error.** A bot that gets a 400 knows the submission failed and can try again. A 200 would have ended the conversation.
- **It doesn't look like the other errors.** Every check a person is likely to trip (a field that's too short) has a friendly message I wrote myself, like `"Tell us your name."` The honeypot rule had no message of its own, so zod used its default wording. (The length caps, like an 81-character name, don't have custom messages either, but people rarely hit those.)
- **"<=0 characters" describes a field that must stay empty.** No real form field works that way. A script only has to leave fields blank one at a time until that message goes away.

Here's what the zod issue holds before the route trims it down, from my test today:

```
code     too_big
maximum  0
path     ["website"]
message  Too big: expected string
         to have <=0 characters
```

The message comes from zod's English locale (`v4/locales/en.js`, line 75). It's built from a template along the lines of `Too big: expected <origin> to have <=<maximum> <unit>`, which is why it reads `<=0 characters`.

## Let the schema accept it and the route decide

The fix that went in on 6 October was to stop treating a filled honeypot as invalid input. The schema accepts any string, and the route checks the value after parsing:

```ts
website: z.string().optional(),
```

```ts
const { website, ...fields } = parsed.data;
if (website) {
  // Bot filled the honeypot. Answer like
  // a success so it stops retrying.
  return NextResponse.json(
    { ok: true, delivered: false });
}
```

I checked the site's dev instance on the Pi today. A filled honeypot gets a 200 and a bad name still gets the friendly 400:

```
honeypot -> {"ok":true,
             "delivered":false} [200]
invalid  -> {"ok":false,
             "error":"Tell us your name."}
             [400]
```

The leads file was the same size, with the same 6 October timestamp, before and after, so the honeypot request saved nothing.

## Two smaller traps in the max(0) version

**With today's route, it only leaks to well-made bots.** zod reports issues in field order, and the route only returns the first one. In my test, when I filled the honeypot and also gave a one-letter name, zod's first issue was `"Tell us your name."` Because `website` is the last field in the schema, the `<=0 characters` message only comes first when every other field is valid. That's exactly the bot you most want to stay quiet to.

**If `max(0)` stands alone, it rejects anyone who leaves the field out.** In my test, when a body with no `website` key at all met a bare `z.string().max(0)`, zod rejected it with `Invalid input: expected string, received undefined`. My form wouldn't hit this, because it builds the body with `Object.fromEntries(new FormData(form))`, and that always sends the hidden input as an empty string. Any other client, like a `curl` call or a future mobile app, would be turned away. I don't know whether the October rule had `.optional()`, so this comes from my test today, not from what happened in October.

## The fix still has a tell

A real enquiry gets `{"ok":true,"delivered":true}` back when the lead reaches the Discord channel it is sent to. The honeypot answer says `"delivered":false`. A careful script could compare the two. The difference isn't a clean signal, because a real lead whose Discord push fails also gets `delivered:false`. I haven't changed it. If I do, the honeypot branch should send back exactly what a successful real submission does.

## What I don't know

- What the October route actually sent. My note says the 400 named the field, so that route may have returned the issue's `path` too. The reply I show above is rebuilt from today's route.
- Whether any real bot ever hit the `max(0)` version. The only 400s I know about came from my own tests.
- How bots treat fields hidden with `display: none`, which is what the site uses. I didn't test any bots.

## Where I learned this

- zod 4.6.5's English locale ([`src/v4/locales/en.ts` on GitHub](https://github.com/colinhacks/zod/blob/v4.6.5/packages/zod/src/v4/locales/en.ts)), for where the default `too_big` message comes from.
- My own test: a few lines of Node 24 that run cut-down copies of the old and new schemas (name plus honeypot) against a bot body, a person's body and a typo.
- The project's history note from 6 October, which recorded the `max(0)` version as a gotcha, plus today's requests against the dev instance.
