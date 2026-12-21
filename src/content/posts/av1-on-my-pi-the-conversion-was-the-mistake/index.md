---
title: "My Pi 5 could transcode the AV1 film. Converting it was the mistake"
description: "One AV1 film reached my Pi's media library and I assumed the Pi couldn't cope. Measured today, it can, for one viewer. The H.264 copy I made instead buffered and lost its audio."
date: 2026-12-20
category: tech
tags: ["raspberry-pi", "self-hosting", "ffmpeg", "video"]
draft: false
---

My Raspberry Pi 5 runs a small media app for my own film and TV library. Browsers play only some video formats, so the server sends anything outside a short list through an ffmpeg transcode. In September the first film encoded in AV1, a newer and more efficient video codec, arrived in the library, and my notes from that day say AV1 decoding on the Pi "is far heavier than hevc. Untested, may need a one-off re-encode to h264."

I never tested it. A month later I re-encoded the film to H.264, and that copy caused the only real problems this film ever had. Today I measured what the Pi actually does with AV1, which is what I should have done first.

## The server's list decided, not the browser

The server decides per file whether a browser can play it as-is. In September, and still today, the list of video codecs it treats as browser-safe had one entry:

```js
const BROWSER_VIDEO = new Set(['h264']);
```

Anything else goes down the HLS path. HLS splits a video into short segments behind a playlist file. My server cuts 6-second segments and runs one ffmpeg process for each, re-encoding to 720p H.264 with x264's fastest preset. So an AV1 file meant decoding AV1 on the Pi's CPU for every 6 seconds of film the player asked for.

My notes from that week also have a line saying the server took a playlist request for the film and no ffmpeg was running afterwards, "so that transcode died". That was the wrong conclusion. In the server as it was on that day, a playlist request runs only `ffprobe` to read the duration and writes out the segment list. ffmpeg starts when the player asks for a segment. No ffmpeg after a playlist request is what a healthy server looks like, so I had no evidence that anything failed.

## One AV1 viewer fits on the Pi, two don't

The original AV1 file is gone, so I made a stand-in. I took 30 seconds of the film from the library copy and re-encoded it on the Pi with SVT-AV1, 10-bit, at about 2.3 Mbps:

```text
codec   av1, Main profile, level 8
pixels  1920x1040, yuv420p10le
bitrate 2,248,959 b/s (video + Opus)
```

That matches the codec string the phone reported for the original file (more on that below). It is still a re-encode of an H.264 copy, not the original release, so take the numbers as close rather than exact.

The Pi 5 has no hardware AV1 decoder. Its only video decode block is HEVC-only, and v4l2 lists one decoder device, `rpi-hevc-dec`, that accepts nothing but HEVC. AV1 is decoded in software by dav1d. Decoding alone, with nothing written out:

```text
frame=719 fps=97 speed=4.03x
```

That is four times faster than playback. The real question is the whole segment job, decode plus the H.264 re-encode, so I ran the server's exact ffmpeg arguments on 6-second segments of both clips. Wall time per segment, in seconds:

```text
source  runs (6 s of video each)
h264    1.80 to 2.51
av1     3.37 to 4.84
```

Those ranges cover both the current settings and the September ones, which made every frame a keyframe; the difference was small. AV1 costs about twice as much as H.264 here, but every segment finished in less than the 6 seconds it plays for. The slowest run, 4.84 s, was the first one, straight after the 107-second AV1 encode had pushed the load average to 8.3.

Then two viewers at once, two segments in parallel:

```text
source  each segment
h264    4.33, 4.35
av1     7.33, 7.60
```

That is where AV1 breaks. Two people watching AV1 at once would each get 6 seconds of video every 7.5 seconds or so, and both players would stall. For one viewer, which is my real use, the Pi keeps up with headroom to spare.

## The phone could play it raw

The other half of this is that the transcode wasn't needed for my phone at all. On 20 October I tested real playback of sample files on my phone, a Poco X4 Pro running Chrome on Android, with a small test page. For the AV1 original it logged (trimmed):

```text
mp4: video ✔ av01.0.08M.10 · audio ✔ opus
decode: ✔ supported ✔ smooth ✘ hardware
✔ video 1920x1040, 182 frames, 8 dropped
```

`av01.0.08M.10` is the AV1 codec string as defined in the [AV1 ISOBMFF spec](https://aomediacodec.github.io/av1-isobmff/#codecsparam): profile 0 (Main), level 8, tier M (Main), 10-bit. The phone said it could decode that in software, not hardware, and then did: 182 frames played and 8 dropped. In the same test it showed no picture at all for 10-bit HEVC, the older codec I'd have guessed was the safer one.

So my list of one codec was too narrow, and a longer list built from guesses would have been wrong too.

## The H.264 copy was the real problem

I didn't have that answer when I set up the conversion. The re-encode to H.264 (x264, CRF 21, run on my Windows laptop rather than the Pi) finished 13 minutes after the phone test, the same morning. My notes say the AV1 original was 2.4 GB. The copy in the library today is:

```text
5,991,941,159 bytes, 6.31 Mbps, 7593 s
```

That is about two and a half times the size. The same afternoon the film buffered when played over my Cloudflare tunnel. The Pi was fine (3% CPU), but the tunnel delivered about 2.5 to 3.4 Mbps, less than the new file's average bitrate. The AV1 original, at about 2.5 Mbps by my notes, would have fit.

The worse problem came later that day. Audio stopped at 1:18:34 of a 2:06:33 film. The converted file's audio track simply ended at 4714.86 s, and my conversion script's check had passed it because it compared only the container's duration, which reports the longest track. I recovered the audio from a partial copy of the original, and the conversion script now checks each track's last packet (trimmed and wrapped):

```bash
a1=$(ffprobe -v error -select_streams a:$k \
  -show_entries packet=pts_time -of csv=p=0 "$tmp" \
  | sort -n | tail -1)
awk -v a="$d0" -v b="$a1" \
  'BEGIN{exit !(b>0 && (a-b)<5)}' || abad+=" a:$k=${a1}s"
```

Comments in the script record two later catches: another film with an audio track that stopped early, and one whose video stopped early. The library copy of this one now has audio to the last second, which I re-checked today: the AAC track runs the full 7593 s and its final 3 seconds decode cleanly.

## The app now asks the browser first

The fix that mattered was letting the browser answer for itself. The server still says "needs HLS" for anything outside 8-bit H.264 with AAC or MP3 audio, but the watch page now builds the exact codec string and asks the browser before it falls back (trimmed and wrapped):

```js
av1: () =>
  `av01.0.${String(vlevel ?? 8).padStart(2, '0')}M.${ten ? '10' : '08'}`,
// ...
return MediaSource.isTypeSupported(`video/mp4; codecs="${v()}"`) &&
  (!acodec || MediaSource.isTypeSupported(`audio/mp4; codecs="${a}"`));
```

If it says yes, the page requests the raw file. If playback then errors or the video has no picture, it drops back to the HLS transcode. The fallback matters because, as [MDN puts it](https://developer.mozilla.org/en-US/docs/Web/API/MediaSource/isTypeSupported_static), the method returns `true` if the type and codec "are _likely_ to be supported", which is not a promise. In my October test its answer matched real playback for all six sample files.

## Measure, ask the browser, check every track

- **Measure before converting.** I wrote "far heavier" and "untested" in the same note and then acted on the first half. Ten minutes of ffmpeg would have shown that one AV1 viewer fits on a Pi 5.
- **A fixed codec list goes stale.** Asking the browser with `MediaSource.isTypeSupported()`, with a fallback for when it's wrong, beats a list I have to keep guessing at.
- **Check every track after a re-encode.** Container duration reports the longest track, so any one track that stops early still passes a duration check.

## Where I learned this

- [AV1 Codec ISO Media File Format Binding, codecs parameter](https://aomediacodec.github.io/av1-isobmff/#codecsparam): how `av01.0.08M.10` is built.
- [MDN: MediaSource.isTypeSupported()](https://developer.mozilla.org/en-US/docs/Web/API/MediaSource/isTypeSupported_static): what the browser's answer does and doesn't promise.
- My own runs on the Pi today: ffmpeg 7.1.3, dav1d 1.5.1, SVT-AV1 2.3.0, x264 0.164, on a Raspberry Pi 5 Model B.
