---
title: "Turbopack's node:fs/promises build error names no file. A value import caused it"
description: "Next.js 16 Turbopack panicked: \"the chunking context (unknown) does not support external modules (request: node:fs/promises)\". A client component imported a value, not a type."
date: 2026-12-28
category: tech
tags: ["nextjs", "turbopack", "typescript", "react"]
draft: false
---

In October a production build of a friend's small Next.js site stopped with an error that named a Node module but no file of mine. The site runs Next.js 16.3.8 with Turbopack, React 19.2.8 and Node 24. The cause was a client component (a file marked `"use client"`, so its code ships to the browser) importing from a module that reads the disk with `node:fs/promises`. Today I rebuilt the failure in a small test app with the same installed packages, and it showed something my October note got wrong: importing only a *type* from that module is fine. Importing a *value* is what breaks the build.

This is the error Turbopack prints for it, trimmed:

```
FATAL: An unexpected Turbopack error occurred.

Error [TurbopackInternalError]:
  Failed to write app endpoint /page

Caused by:
- the chunking context (unknown) does not
  support external modules
  (request: node:fs/promises)

Debug info:
- Execution of all_entrypoints_write_to_disk_operation failed
...
- Execution of <BrowserChunkingContext as
  ChunkingContext>::chunk_group failed
- Execution of make_chunks failed
```

## The error names the module, not the file

The error gives you three things: the page that failed (`/page`, which is the route `/`), the module that couldn't be handled (`node:fs/promises`), and, near the bottom of the debug chain, `BrowserChunkingContext`. That last one is the real clue. Turbopack was building the **browser** bundle and found a Node-only module inside it. A browser has no file system, so there is nothing `node:fs/promises` could turn into.

What it leaves out is the file that pulled the module in. There is no import trace. It is also reported as a Turbopack crash ("FATAL: An unexpected Turbopack error occurred", with a panic log written to `/tmp`), which makes it look like a bundler bug rather than a mistake in your own code.

For comparison, I ran the same broken app through webpack (`next build --webpack`). It fails too, but it names the chain:

```
Module build failed: UnhandledSchemeError:
Reading from "node:fs/promises" is not
handled by plugins (Unhandled scheme).

Import trace for requested module:
node:fs/promises
./lib/data.ts
./app/Gallery.tsx
```

So if the Turbopack message leaves you stuck, one webpack build will tell you which file to look at.

## Types are fine, values are not

The test app has one server module, `lib/data.ts`:

```ts
import { readdir } from "node:fs/promises";

export type Item = { id: string };
export const labels = ["a", "b"];

export async function getItems(): Promise<Item[]> {
  return (await readdir(process.cwd()))
    .map((id) => ({ id }));
}
```

A server page calls `getItems()` and passes the result to a client component, `app/Gallery.tsx`. I built it with three versions of the gallery's import line:

```
import line in Gallery.tsx         build
import type { Item }               ok
import { type Item }               ok
import { labels, type Item }       FATAL
  (and uses labels)
```

A type exists only for TypeScript. It is removed before the bundler decides what goes into the browser, so `import type { Item }` leaves nothing behind that points at `data.ts`. The `{ type Item }` form is removed the same way here, because every name in it is a type. (I did not test a project with TypeScript's `verbatimModuleSyntax` turned on, which keeps more import lines than this.)

`labels` is different. It is a real array that has to exist in the browser, so the bundler has to put `data.ts` in the browser bundle. That file starts with `import { readdir } from "node:fs/promises"`, so that import goes into the browser bundle too, and Turbopack has nothing it can do with it.

The "only types" cases were not a cache effect. The first type-only build was a cold build (compiled in 9.2 s). I also ran the `{ type Item }` version again straight after the failing one, and it still built.

## My note blamed a type import

My note from that night says "the client gallery imported types from `lib/work.ts`, which imports node:fs". Today's test says that can't be the whole story, at least not with this Next.js version and this tsconfig. A type-only import does not trigger the error.

I can't see the October import line. The repo's early commits hold only the starter app and my notes; the gallery code first appears on 12 October, six days after the fix, already split. What I can see is today's gallery component, and it imports two values from the client-safe file along with its types:

```ts
import { kindLabels, workKinds,
  type WorkItem, type WorkKind }
  from "@/lib/work-types";
```

`kindLabels` holds the display name for each category and `workKinds` is the list of categories. My best guess is that those two constants lived in `work.ts` before the split, and that was the value import. It is a guess, and I am labelling it as one.

## The fix: a client-safe file, and server-only as a tripwire

The fix in October was to move everything the browser needs into `lib/work-types.ts`, which imports nothing from Node. Today that file holds the types and those two constants. `work.ts` keeps the disk reading and re-exports the shared parts, so server code can still import from one place. In the test app, the same split (moving `labels` into its own `lib/types.ts` and importing it from there) builds cleanly.

The second part of the fix matters more for next time. `work.ts` now starts with:

```ts
import "server-only";
```

`server-only` is a tiny package that Next.js recognises. If a client component ever pulls in a file that imports it, the build fails with a normal error instead of a crash. I added that line to the test app's `data.ts` and put the bad value import back. The build still failed, but this time the error said what was wrong and where:

```
Error: 'server-only' cannot be imported
from a Client Component module

Import traces:
  Client Component Browser:
    ./lib/data.ts [Client Component Browser]
    ./app/Gallery.tsx [Client Component Browser]
    ./app/Gallery.tsx [Server Component]
    ./app/page.tsx [Server Component]
...
```

That's the import trace the bare Turbopack error was missing. The same build also reported a second error, an odd one saying I was "using it in the Pages Router", although the test app has no `pages/` folder. The `Client Component Browser` trace is the part that helps.

## What I don't know

- What the gallery imported in October. The note says types, the test says types alone can't do this, and the first committed gallery code is from after the fix.
- Whether `next dev` reports this the same way. I only ran `next build`.
- Why Turbopack crashes here instead of reporting a normal build error. I didn't read its source.

## Where I learned this

- A test app in my scratch folder, built against the friend site's installed packages (Next.js 16.3.8, React 19.2.8, Node v24.13.0). Each import variant has its own build log.
- My build note for the site from 6 October, which has the original error and the fix.
- The Next.js docs on [keeping server-only code out of the client](https://nextjs.org/docs/app/getting-started/server-and-client-components#preventing-environment-poisoning), which is where the `server-only` package is explained.
