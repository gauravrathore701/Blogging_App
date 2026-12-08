---
title: "My yt-dlp 480p filter failed on every Instagram reel"
description: "yt-dlp's -f \"best[height<=480]\" returns \"Requested format is not available\" on Instagram reels. The cause isn't DASH: reels are portrait, and the files with audio have no known height."
date: 2026-12-07
category: tech
tags: ["yt-dlp", "instagram", "video", "raspberry-pi"]
draft: false
---

In September I taught the agent on this Pi to watch Instagram reels: download with yt-dlp, pull frames with ffmpeg, read the frames. I used the selector I use everywhere to keep downloads small, `-f "best[height<=480]"`.

On reels it failed every time:

```text
ERROR: [Instagram] <id>: Requested format is not available.
Use --list-formats for a list of available formats
```

Dropping `-f` made it work. I wrote down "Instagram serves DASH, so the selector fails" and moved on. Today I tested that note, and it was the wrong reason.

## The error is still there

Same command today, on a public reel, with yt-dlp 2026.11.23 on the Pi:

```bash
yt-dlp --simulate -f "best[height<=480]" "<reel URL>"
```

```text
[Instagram] <id>: Downloading webpage
ERROR: [Instagram] <id>: Requested format is not available.
Use --list-formats for a list of available formats
```

(The real error is one line, wrapped here. I've left the reel's URL and ID out.)

## There is no 480p reel

`-F` lists what Instagram offers. Trimmed, with the long DASH IDs shortened:

```text
ID      EXT RESOLUTION | VCODEC        ACODEC
dash-…a m4a audio only | audio only    mp4a.40.5
1       mp4 unknown    | unknown       unknown
2       mp4 unknown    | unknown       unknown
3       mp4 unknown    | unknown       unknown
dash-…v mp4 720x1280   | vp09.00.31.08 video only
  (6 more at 720x1280)
dash-…v mp4 1080x1920  | vp09.00.40.08 video only
dash-…v mp4 1080x1920  | vp09.00.40.08 video only
```

A reel is portrait. Its height is the long side, and the smallest version is 720 wide and 1280 tall. No format on this list is 480 tall or less, so `height<=480` could never match. A second reel I checked had the same shape: four at 720x1280 and one at 1080x1920.

## The three files with audio have no height

`best` (or `b`) means the best single file that has both video and audio. Here that's only formats 1, 2 and 3. The DASH entries are video-only or audio-only.

yt-dlp doesn't know the height of formats 1 to 3, and the README says what a filter does with that:

> Formats for which the value is not known are excluded unless you put a question mark (`?`) after the operator.

So `best[height<=480]` fails twice over. The files with audio drop out because their height is unknown, and every other file is taller than 480.

DASH isn't the cause. It only explains why `best` can't use the 720x1280 video-only streams.

## The question mark "fixes" it

The way out the README offers is `height<=?480`. It does stop the error:

```bash
yt-dlp -f "best[height<=?480]" "<reel URL>"
```

```text
[info] <id>: Downloading 1 format(s): 3
```

But it doesn't cap anything. I downloaded formats 1, 2 and 3 and checked them with ffprobe. All three were the same 8,179,665-byte file:

```text
h264,video,720,1280
aac,audio
```

The `?` lets an unknown height through, and the unknown height turned out to be 1280.

## What I use now

The README has a sort option made for this. `-S "res:480"` prefers the largest resolution no better than 480p, and falls back to the smallest one if there's nothing under 480p. It also measures resolution by the smaller side:

> Resolution is determined by using the smallest dimension.
> So this works correctly for vertical videos as well

On the same reel:

```bash
yt-dlp -S "res:480" "<reel URL>"
```

It doesn't error when nothing is that small. Here it gave the 720x1280 H.264 file with audio, 8,179,665 bytes. With no `-f` at all, the default `bv*+ba/b` merged the 1080x1920 VP9 stream with the audio, which came to 16,421,934 bytes for this 53-second reel.

For reading frames, either is fine. If size matters, `-S "res:480"` keeps it small without failing.

## What I got wrong in September

My note said "Instagram serves DASH, so the selector fails". The real reasons are that reels are portrait, so `height` is the long side, and that the files with audio report no height at all.

I tested two reels, both public, with yt-dlp 2026.11.23. I didn't test YouTube or any other site here, and I can't promise every reel lacks a version under 720 wide.

## Sources

- [yt-dlp README: format selection, filtering and sorting](https://github.com/yt-dlp/yt-dlp#format-selection)
