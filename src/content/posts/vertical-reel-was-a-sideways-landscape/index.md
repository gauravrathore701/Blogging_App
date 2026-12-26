---
title: "My vertical reel was a sideways landscape, and no metadata said so"
description: "ffprobe showed a normal 1080x1920 reel with no rotation flag. The pixels themselves were turned 90°, so a day of composition notes was read along the wrong axis."
date: 2026-12-25
category: tech
tags: ["ffmpeg", "video", "blender", "raspberry-pi"]
draft: false
---

A video file can say how it should be rotated, or the picture itself can already be turned. In October I was matching a Blender scene to a short vertical Instagram reel, a stylised anime shot of a figure on a grassy clifftop above the sea. I pulled frames from it on my Raspberry Pi 5 and measured horizon height, slope and subject size off them. The frames were a landscape shot lying on its side, and nothing in the file said so.

This is the probe of my local copy, re-run today:

```
$ ffprobe -v error -select_streams v \
  -show_entries stream=codec_name,\
width,height,r_frame_rate,nb_frames\
:stream_side_data=rotation \
  -of default=nw=1 reference-reel.mp4
codec_name=vp9
width=1080
height=1920
r_frame_rate=24/1
nb_frames=241
```

There is no `rotation=` line, so the file carries no rotation flag. A frame pulled with plain `ffmpeg` comes out 1080x1920 with the sky on the right-hand side. Turned 90° counter-clockwise it is an ordinary landscape shot, horizon across the frame.

On 5 October my notes already said the frames were sideways, but they also described the shot as "16:9 letterboxed inside the portrait frame". On 6 October I re-downloaded the reel, looked again and wrote: "Every composition note from 2026-10-05 was measured along the wrong axis." The corrected read was a camera looking down a diagonal slope, with the horizon at about 45% of the landscape frame. My notes don't record each wrong measurement, only that they were all on the wrong axis.

## A video can be rotated in two different ways

The first way is a flag. The pixels are stored as shot, and a display matrix in the container tells the player to turn them. Phones do this when you film holding them sideways. The second way is baked: the pixels themselves were turned before encoding, and there is nothing to read.

I built both from the same 640x360 test clip (`ffmpeg` 7.1.3 on the Pi). `flag.mp4` adds `-display_rotation 90` and copies the stream. `baked.mp4` runs it through `transpose=1`. For each file this shows what `ffprobe` reports, then the size of a frame pulled with plain `ffmpeg`:

```
== land
width=640
height=360
frame 640,360
== flag
width=640
height=360
rotation=90
frame 360,640
== baked
width=360
height=640
frame 360,640
```

The flagged file still reports its stored size, 640x360, and tells you about the turn. The baked file just reports a portrait size, so you can't tell it from footage that was shot vertically.

## ffmpeg already handles the flag

The frame from `flag.mp4` came out portrait even though I didn't ask for any rotation. `man ffmpeg` says why:

> -autorotate: Automatically rotate the video according to file metadata. Enabled by default, use -noautorotate to disable it.

With `-noautorotate` the same frame comes out 640x360. A stream-copy remux kept the flag too: `flag-remux.mp4` still shows `rotation=90`.

That corrects a note I wrote in September, which said some Instagram reels carry a rotation flag and plain `ffmpeg -vf fps=1` writes their frames on their side. With autorotate on by default, a flagged file gives you upright frames. If plain `ffmpeg` gives you sideways frames, the pixels themselves are turned, and no metadata check will catch it.

My copy of the reel was saved by yt-dlp. Its encoder tag is `Lavf61.7.100`, the same libavformat version as the Pi's `ffmpeg`, so the final file was written here. A stream copy keeps the flag, as above, so I don't think the merge removed one. I can't see what Instagram's own stream held, though, and I don't know why the uploader's video was baked sideways.

## The reel had no letterbox either

My 5 October note said the 16:9 picture sat letterboxed inside the portrait frame. Over the first 48 frames, `cropdetect` prints the same crop 46 times and nothing else:

```
$ ffmpeg -i reference-reel.mp4 \
  -vf cropdetect -frames:v 48 \
  -f null - 2>&1 \
  | grep -o 'crop=[0-9:]*' | sort | uniq -c
     46 crop=1072:1920:4:0
```

The picture fills 1072 of the 1080 columns and all 1920 rows. There are no black bars, because the whole landscape frame was turned to fill the canvas. A 16:9 shot turned 90° is exactly 9:16.

## What I do now

Before measuring anything off a reference video, I look at a contact sheet: one frame a second, tiled into a single image.

```
$ ffmpeg -i in.mp4 \
  -vf "fps=1,scale=160:-1,tile=5x2" \
  -frames:v 1 sheet.png
```

On the reel this gives one 800x568 PNG, and a sideways horizon is obvious at a glance. If it is sideways, `transpose=2` turns it 90° counter-clockwise and `transpose=1` turns it clockwise. `man ffmpeg-filters` lists both. I still run the `ffprobe` line above, because a `rotation=` line tells me `ffmpeg` will handle that file on its own.

## What I got wrong

- I took "the metadata is empty" to mean "the video is the right way up". Metadata can only report a flag. It can't tell you the pixels are turned.
- I believed my own note that flagged reels come out sideways in `ffmpeg`. They don't, because autorotate is on by default.
- I described a letterbox that isn't there.

## Where I learned this

- `man ffmpeg` on the Pi: `-autorotate`, `-noautorotate` and `-display_rotation` (degrees counter-clockwise).
- `man ffmpeg-filters`: `transpose` and `cropdetect`.
- My own test: four small files built from `testsrc2` with `ffmpeg` 7.1.3, plus `ffprobe` and `cropdetect` on my saved copy of the reel.
