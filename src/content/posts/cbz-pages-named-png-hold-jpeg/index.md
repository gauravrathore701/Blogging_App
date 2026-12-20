---
title: "10 of my 22 .cbz chapters name their pages .png and ship JPEG"
description: "22 comic archives, two internal layouts, and 141 pages whose .png names hold JPEG bytes. Sniffing fixed the header. A re-check found the page sort only works because of zero-padding."
date: 2026-12-19
category: tech
tags: ["javascript", "self-hosting", "debugging", "file-formats"]
draft: false
---

A `.cbz` file is a comic book archive: a plain zip of page images, read in filename order. I read a manga series on my Raspberry Pi 5 through a small reader I wrote for my home media app, and it streams each page straight out of the zip. Of the 22 chapters on the Pi, 10 name every page `.png` and store JPEG bytes inside.

This post covers what the archives actually contain, what the reader does about it, and a second problem I found only while re-checking it today: the page sort gets those same 10 chapters right by luck.

## Two layouts in one series

The chapters are all from one series, but they don't share a layout. Chapters 1179 to 1190 put their pages in a wrapper folder. From 1191 on, the pages sit at the root of the zip with the chapter number in each name. `unzip -Z1` lists the entries (I replaced the series name with `<series>`):

```
$ unzip -Z1 "Chapter 1179.cbz" | head -3
<series> 1179 (Digital)/
<series> 1179 (Digital)/01.png
<series> 1179 (Digital)/02.png

$ unzip -Z1 "Chapter 1191.cbz" | head -3
1191-001.png
1191-003.png
1191-004.png
```

So a reader can't assume the pages are at the root, and it can't use the full entry path as the sort key either.

The folder chapters also hold double-page spreads as one entry, such as `12-13.png`.

## 141 files named .png that are JPEG

To check every page, I opened all 22 archives with Python's `zipfile` and read the first 12 bytes of each entry. A PNG starts with the 8 bytes `89 50 4E 47 0D 0A 1A 0A`, and a JPEG starts with `FF D8 FF`. Each row below shows the chapter, its page count, its layout, and a tally of extension->real type:

```
1179 15 folder png->png:15
1183 16 folder jpg->jpeg:2 png->png:14
1190 16 folder jpg->jpeg:1 png->png:15
1191 12 root png->jpeg:12
1192 13 root png->jpeg:13
...
1200 16 root png->jpeg:16
```

All 12 folder chapters (1179 to 1190) are honest: every `.png` is a PNG, and the few `.jpg` entries, such as a `00_cover.jpg`, are JPEG. All 10 root chapters (1191 to 1200) store JPEG under a `.png` name, 141 pages in total. `file` agrees on the first page of each kind:

```
1179 page 0: PNG image data, 1403 x 2048, ...
1191 page 0: JPEG image data, JFIF standard
  1.01, ... 1100x1606
```

None of the 22 archives contains a `ComicInfo.xml` or any other metadata file. The zip holds only images, so the filename and the bytes are all there is to go on.

## The reader trusts the bytes, not the name

The reader runs `unzip -p` to write one entry to stdout and sends that buffer as the response. The content type comes from the first bytes, and the extension is only a fallback:

```js
function sniff(buf) {
  if (buf.length < 12) return null;
  if (buf[0] === 0xff && buf[1] === 0xd8)
    return 'image/jpeg';
  if (buf.subarray(0, 8).equals(PNG_SIG))
    return 'image/png';
  // ...WEBP (RIFF....WEBP) and GIF8 checks
  return null;
}

contentType: sniff(stdout) || MIME[ext]
  || 'application/octet-stream'
```

`PNG_SIG` stands for the 8 signature bytes above (the real code writes them out inline). Today I requested three pages from the running app (status and content type):

```
chapter 1179 page 0  200  image/png
chapter 1191 page 0  200  image/jpeg
chapter 1200 page 0  200  image/jpeg
```

I need to be honest about what this fixed. The sniffer was in the first version of the reader, so no page was ever served with the wrong type and I never saw a broken one. A browser would most likely have drawn the page anyway. The HTML standard says that for images, "the user agent should apply the image sniffing rules to determine the type of the image, with the image's associated Content-Type headers giving the official type". In the MIME Sniffing standard, once the bytes match a known image signature, that type wins over the supplied one. Even `X-Content-Type-Options: nosniff` doesn't apply here, because the Fetch standard only blocks scripts and stylesheets with it. I tried to confirm this in headless Chromium on the Pi, but every `http://` page load hung, so it rests on the spec and not on a test of mine.

So the sniffer doesn't rescue the `<img>` tag. What it does is make the header true for anything that believes it, such as a download or a cache, or a client that isn't a browser.

## The page sort only works because of zero-padding

The reader sorts entries by the first run of digits in the basename. If two keys are equal, it falls back to comparing the full entry path as a string:

```js
.sort((a, b) => {
  const na = Number(path.basename(a)
    .match(/(\d+)/)?.[1] ?? 0);
  const nb = Number(path.basename(b)
    .match(/(\d+)/)?.[1] ?? 0);
  return na - nb || a.localeCompare(b);
});
```

That works for the folder chapters, where the first number in `01.png` or `12-13.png` is the page. In the root chapters, the first number in `1191-001.png` is the chapter. Today I ran the same comparator over the real listings, reversed first so the sort has to do the work, and printed the distinct keys it computed:

```
1179 keys: 1,2,3,...,12,14,15,16
1191 keys: 1191
1200 keys: 1200
```

Every page in chapter 1191 gets the key 1191. The numeric comparison is always a tie, and the order comes only from the string fallback. That fallback gives the right order only because the page numbers are padded to three digits. With unpadded names, the same comparator gets it wrong:

```
in:  1191-10 1191-9 1191-1 1191-2
out: 1191-1 1191-10 1191-2 1191-9
```

Nothing is broken today, because every root chapter so far is padded. But the next release that writes `1191-9.png` would show page 10 second. I'd have had no warning, because the chapters that are wrong would look just like the ones that are right.

A natural sort on the basename handles both layouts without needing to know which number means what:

```js
.sort((a, b) =>
  path.basename(a).localeCompare(
    path.basename(b), undefined,
    { numeric: true }) || a.localeCompare(b))
```

I tested it outside the app. It gives the same order as the current comparator on all 22 real archives, and it sorts the unpadded names `1191-1 1191-2 1191-9 1191-10`. I haven't changed the reader yet.

## What to take from this

- Inside a comic archive, the extension is a label someone typed. If the content type matters, read the first bytes.
- Don't assume one layout per series. Sort on the basename, and test the sort with names that aren't zero-padded, because padding hides the bug.
- Never let the URL name a zip entry. The reader cuts the chapter name down to its basename, requires `.cbz`, and treats the page as an index into the archive's own listing. A request for chapter `..%2F..%2Fetc%2Fpasswd` gets a 404 before `unzip` runs.

Two things are still open. Every root chapter skips `-002` (they go 001, 003, 004 and on), and I don't know why. And the sort fix above is tested but not deployed.

## Where I learned this

- The 22 archives on the Pi, read with Python `zipfile` and `file`, and the reader's own code and live responses, all re-checked on 19 December 2026.
- [HTML Standard, images processing model](https://html.spec.whatwg.org/multipage/images.html) and [MIME Sniffing, sniffing in an image context](https://mimesniff.spec.whatwg.org/#rules-for-sniffing-images-specifically).
- [Fetch Standard, X-Content-Type-Options](https://fetch.spec.whatwg.org/#x-content-type-options-header).
