---
title: "My rehype plugin stopped working in Astro 7"
description: "Astro 7 renders Markdown with Sätteri, not remark and rehype. What happens to an old rehypePlugins setup, and the Sätteri plugin this blog uses to open outside links in a new tab."
date: 2026-12-05
category: tech
tags: ["astro", "markdown", "javascript", "self-hosting"]
draft: false
---

In September I wanted every outside link on this blog to open in a new tab. That's normally a five-minute job in Astro: write a small rehype plugin, or install `rehype-external-links`, and list it under `markdown.rehypePlugins`.

On Astro 7.2.10 the build failed before it rendered a single page. Astro 7 doesn't send Markdown through remark and rehype any more. It uses a new processor called Sätteri, and guides written before Astro 7 all show the old setup.

I rebuilt every version of this again today, in a scratch copy of the blog, to show exactly what each one does.

## The old setup fails the build

This is the config most guides show, with a plain rehype plugin that adds `target="_blank"` to `http(s)` links:

```js
// astro.config.mjs
import rehypeExt from './rehype-ext.mjs';

export default defineConfig({
  markdown: {
    rehypePlugins: [rehypeExt],
  },
});
```

`astro build` stops with exit code 1:

```
`markdown.remarkPlugins`, `markdown.rehypePlugins`, and
`markdown.remarkRehype` run on the `unified` processor from
`@astrojs/markdown-remark`, which is no longer installed by default
now that Sätteri is the default Markdown processor. Install it with:
  npm install @astrojs/markdown-remark
```

So Astro 7 hasn't removed `rehypePlugins`. The [upgrade guide](https://docs.astro.build/en/guides/upgrade-to/v7/) says these options "still work, but now also require `@astrojs/markdown-remark` to be installed". That package holds the old remark/rehype pipeline, and Astro no longer installs it for you.

## Installing the old pipeline works, with a warning

I installed it in the scratch copy. npm reported `added 125 packages`, which is the whole unified toolchain coming back. The build then passed, all 103 outside links got `target="_blank"`, and Astro printed:

```
[astro] `markdown.remarkPlugins`, `markdown.rehypePlugins`, and
`markdown.remarkRehype` are deprecated. Pass them to `unified({...})`
from `@astrojs/markdown-remark` directly instead.
```

If you depend on rehype plugins you can't replace, this is a fine way to stay. The warning, and Astro's unified processor reference, say to move them into `markdown.processor: unified({ rehypePlugins: [...] })` instead.

I compared the two builds. After undoing entity escaping (`&amp;` against `&#x26;`, for example) and ignoring whitespace, 35 of the 36 pages were identical. The odd one out had a quoted `"/"`, which the old pipeline turned into `”/”` and Sätteri into `“/”`.

## Mixing the two setups does nothing

The trap is keeping Sätteri and adding `rehypePlugins` next to it:

```js
markdown: {
  processor: satteri(),
  rehypePlugins: [rehypeExt],
},
```

This builds with exit code 0 and adds the attribute to none of the links. Astro does print one line about it, which is easy to miss in a build log:

```
[astro] `markdown.remarkPlugins`/`rehypePlugins`/`remarkRehype` are
set, but your `satteri` processor doesn't run them. Move them to
`unified({...})` from `@astrojs/markdown-remark` and set
`markdown.processor: unified({...})` if you want them to apply.
```

## The Sätteri plugin this blog uses

I stayed on Sätteri and wrote the plugin against its API. `@astrojs/markdown-satteri` 0.4.0 was already installed as a dependency of Astro, so it only had to be declared in `package.json`. This is the whole file, `src/lib/external-links.mjs`:

```js
// Sätteri hast plugin: open links to other sites in a new tab. Links to
// our own host, and relative links like /blog/..., stay in the same tab.
export default function externalLinks({ site }) {
  const ownHost = new URL(site).hostname;

  return {
    name: 'external-links',
    element: {
      filter: ['a'],
      visit(node, ctx) {
        const href = String(node.properties?.href ?? '');
        if (!/^https?:\/\//i.test(href)) return;
        if (new URL(href).hostname === ownHost) return;
        ctx.setProperty(node, 'target', '_blank');
        ctx.setProperty(node, 'rel', 'noopener noreferrer');
      },
    },
  };
}
```

And the config:

```js
import { satteri } from '@astrojs/markdown-satteri';
import externalLinks from './src/lib/external-links.mjs';

const site = process.env.BLOG_SITE ?? 'https://cursedshrine.com';

export default defineConfig({
  site,
  markdown: {
    processor: satteri({ hastPlugins: [externalLinks({ site })] }),
  },
});
```

A Sätteri hast plugin works on the same HTML tree as a rehype plugin, but it's shaped differently. It isn't a function that walks the tree. It's an object with a visitor per node type. `filter: ['a']` asks for `<a>` elements only, and Sätteri does that filtering in its Rust parser, so the JavaScript only sees the links.

The plugin gets `site` from the config because the dev and live builds use different hosts. A link to the blog's own host stays in the same tab.

## Changing the node directly does nothing

The visitor's `node` is read-only. You change it through `ctx`, as in `ctx.setProperty(node, 'target', '_blank')`.

My first instinct was the rehype habit of writing `node.properties.target = '_blank'`. I tried it today. The build passed with no warning or error and the visitor ran 229 times, but the output had zero `target` attributes. The edits are simply thrown away.

## Edits to the plugin can be served from the cache

Astro caches rendered Markdown between builds (on this blog it's `node_modules/.astro/data-store.json`). Changing `astro.config.mjs` clears it. The log says `Astro config changed` and `Clearing content store`.

Changing only the plugin file doesn't. I built once, changed `'_blank'` to `'_new'` in the plugin and built again. All 103 links still said `_blank`. Running `astro build --force` re-rendered the pages, and all 103 said `_new`.

So if you're working on a Markdown plugin and your change seems to do nothing, rebuild with `--force` before you start debugging.

## One grep proves it worked

Counting the attribute in the built site is the quickest test:

```bash
grep -rho 'target="_blank"' dist | wc -l
```

That gives 103 for this blog today, and 0 for the mixed setup and the direct-assignment plugin. In September I also compared the whole built site against the previous build. Only three posts changed, and only by the two new attributes on their outside links.

## Sources

- [Astro: upgrade to v7](https://docs.astro.build/en/guides/upgrade-to/v7/), the section on Sätteri and the deprecated remark/rehype options
- [Astro: Sätteri processor reference](https://docs.astro.build/en/reference/markdown-processors/satteri/), including `hastPlugins`
- [Astro: unified processor reference](https://docs.astro.build/en/reference/markdown-processors/unified/), including `rehypePlugins` inside `unified({...})`
- [Sätteri on GitHub](https://github.com/bruits/satteri)
- Versions tested: Astro 7.2.10, @astrojs/markdown-satteri 0.4.0, satteri 0.10.5, @astrojs/markdown-remark 7.3.10, Node 24.13.0
