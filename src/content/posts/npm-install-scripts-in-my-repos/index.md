---
title: "npm worms spread through install scripts. Only three of my packages run one, and none needs to"
description: "I counted the install scripts in my own lockfiles: 9 flags in 2,270 entries, 3 that run on my Pi. With scripts off the blog built the same. The catch: the flag also skipped my own prebuild."
date: 2026-12-01
category: tech
tags: ["npm", "supply-chain", "security", "raspberry-pi", "self-hosting"]
draft: false
---

In September 2025 the Shai-Hulud worm spread through npm. Palo Alto's Unit 42 wrote: "The malicious package versions contain a worm that executes a post-installation script." Its second wave in November moved to "Execution during pre-install (instead of post-install)". Either way, the code ran the moment someone typed `npm install`, before any of their own code had started.

So I wanted to know how much code in my own projects runs at install time. Then I wanted to see what breaks if I turn that off.

## One command finds them

You don't need to read `node_modules` to find out. Every `package-lock.json` (version 2 or 3) marks these packages with a flag. The npm docs define it as "A flag to indicate that the package has a `preinstall`, `install`, or `postinstall` script."

This is the check, run in this blog's repo:

```
$ node -e '
const p = require("./package-lock.json").packages;
for (const [k, v] of Object.entries(p))
  if (v.hasInstallScript) console.log(k);
'
node_modules/esbuild
node_modules/fsevents
```

I ran the same check on every lockfile in my projects folder. That covers seven lockfiles across six of my own projects: this blog, a portfolio site, a small Next.js media app, a two-part web app, and two small games. I left out one folder that belongs to someone else.

```
project         entries  scripts  which
this blog         414      2      esbuild fsevents
portfolio         431      2      sharp unrs-resolver
media app          59      1      sharp
web app (live)    439      1      unrs-resolver
web app (web)     439      1      unrs-resolver
React game        399      2      esbuild fsevents
board game         89      0      -
total            2270      9      4 distinct
```

Nine flags in 2,270 lockfile entries, and only four distinct packages. One of them, fsevents, never even installs here: its lockfile entry says `"os": ["darwin"]`, so it's macOS-only. That leaves three packages whose scripts actually run on my Pi: **esbuild**, **sharp** and **unrs-resolver**.

## All three just tidy a prebuilt binary

I read each script in `node_modules`:

- **esbuild 0.28.2:** `"postinstall": "node install.js"`. On Linux it swaps the small JavaScript launcher in `bin/esbuild` for the real native binary, so each call skips a Node startup.
- **sharp 0.34.5:** `"install": "node install/check.js || npm run build"`. It only builds from source if it finds a system libvips (the Pi has none) or `npm_config_build_from_source` is set. Otherwise the prebuilt `@img/sharp-linux-arm64` package does the work.
- **unrs-resolver 1.12.2:** `"postinstall": "node postinstall.js"`. This checks that the prebuilt native binding for the platform is present.

None of them downloads anything or compiles anything on my Pi. All three are there to tidy up or check a prebuilt binary that npm has already installed.

## The blog with scripts off

To test it, I copied this repo twice into `/tmp` and installed one copy each way. I left the real repo untouched.

```
$ npm ci --ignore-scripts --no-audit --no-fund
added 308 packages in 6s

$ npm ci --no-audit --no-fund --foreground-scripts
> esbuild@0.28.2 postinstall
> node install.js
added 308 packages in 5s
```

Both installs had the same 308 packages, and the file lists in `node_modules` were identical. (The lockfile has 414 entries; 106 are optional packages npm skips here, mostly binaries for other platforms.) Both copies built the site with `npm run build`, and `diff -rq` between the two `dist` folders printed nothing.

The only real difference is the file esbuild's script replaces:

```
$ file node_modules/esbuild/bin/esbuild
# scripts off:
Node.js script executable, ASCII text
# scripts on:
ELF 64-bit LSB executable, ARM aarch64, ...
```

With scripts off, esbuild still works. It just goes through the JavaScript launcher first.

For the two other packages, I installed only their `package.json` and lockfile with scripts off, and then loaded the native module:

```
$ node -e "const s=require('sharp');
  console.log('sharp ok', s.versions.sharp,
  s.versions.vips)"
sharp ok 0.34.5 8.17.3

$ node -e "require('unrs-resolver');
  console.log('unrs ok')"
unrs ok
```

Both loaded. I didn't run the full Next.js builds of those apps, so I've only shown that the native modules load, not that every page builds.

## The catch: it also skipped my own build step

This blog's `package.json` has a `prebuild` script, `python3 scripts/make-og-images.py`, which draws the social preview image for each post. Look at how the build starts with and without the flag:

```
$ npm run build
> bloging-app@0.1.0 prebuild
> python3 scripts/make-og-images.py
og images: 0 written, 48 on disk
...

$ npm run build --ignore-scripts
> bloging-app@0.1.0 build
> astro build
...
```

The second build exits 0 and says nothing about the step it skipped. npm documents this: with `ignore-scripts` set, "`npm run` will still run their intended script ... but they will *not* run any pre- or post-scripts."

In this test it made no difference, because all 48 images were already on disk. But if I'd put `ignore-scripts=true` in `.npmrc` to protect my installs, every new post after that would have gone live without a preview image, from a build that looked green.

## npm 12 already blocks this by default

The Pi runs npm 11.6.2. The registry shows two changes that came after it:

- **npm 11.10.0 (11 Feb 2026)** added `min-release-age`. It refuses package versions newer than a set number of days, which gives the registry time to pull a malicious release before you install it.
- **npm 12.0.0 (8 Jul 2026)** blocks dependency install scripts by default. Its changelog says: "Dependency lifecycle scripts are now blocked by default unless allowed by the root package's `allowScripts` policy. After installing, run `npm install-scripts approve` to record approvals and `npm rebuild` to execute newly approved scripts."

One detail matters here: npm 12 blocks *dependency* scripts. My `prebuild` is the project's own script, not a dependency's, so the catch above doesn't apply.

My Pi has neither change, and I haven't installed npm 12 here yet. Going by the numbers above, the allowlist for my projects would hold three entries: esbuild, sharp and unrs-resolver. I'll test that before I change the npm the Pi runs.

## It won't stop code you import

Blocking install scripts stops code that runs when you type `npm install`. It does nothing about a malicious package that you import and run later, during a build or in production. That code runs either way. For that, a release-age delay and a committed lockfile do more than any install flag.

## Check your own projects

Run these in a project folder with a `package-lock.json`:

```
# 1. Which packages run install scripts?
node -e '
const p = require("./package-lock.json").packages;
for (const [k, v] of Object.entries(p))
  if (v.hasInstallScript) console.log(k);
'

# 2. Does your own package.json have
#    pre/post scripts the flag would skip?
node -p 'require("./package.json").scripts'

# 3. Which npm do you have?
npm -v
```

If step 1 prints only packages like these three, a scripts-off install is unlikely to break anything. If step 2 shows a `pre` or `post` script you rely on, use `--ignore-scripts` per command rather than in `.npmrc`, or move to npm 12, where your own scripts still run.

## Where I learned this

- Unit 42, ["Shai-Hulud" Worm Compromises npm Ecosystem in Supply Chain Attack](https://unit42.paloaltonetworks.com/npm-supply-chain-attack/) (25 Nov 2025, updated)
- npm docs, [package-lock.json](https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json/) (`hasInstallScript`)
- npm docs, [config: ignore-scripts](https://docs.npmjs.com/cli/v11/using-npm/config/#ignore-scripts)
- npm CLI [CHANGELOG](https://github.com/npm/cli/blob/latest/CHANGELOG.md) (11.10.0 and 12.0.0 entries)
