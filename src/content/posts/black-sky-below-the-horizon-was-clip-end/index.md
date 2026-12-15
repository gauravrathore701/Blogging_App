---
title: "The black sky below my horizon was the camera's clip_end"
description: "A band of black sky under the horizon came from the camera's clip_end, not the world settings. The depth mask I fixed next turned out to exclude more than the sky."
date: 2026-12-14
category: tech
tags: ["blender", "rendering", "compositing", "debugging"]
draft: false
---

On 29 September I rendered a 10-second pull-back in Blender: a camera rising over a sea of fog at dusk, ending about 160 m above the ground, looking out to the horizon. A dark band sat right under the horizon line, as if the sky carried on below it. The ground plane reached 30 km out, so there should have been haze there, not sky. My notes from that evening have the cause:

```
camera.clip_end (was 4000) clipped the far ground
and showed black sky below the horizon. 60000 here.
```

The world settings were fine. The camera simply stopped looking at 4 km.

## Anything past clip_end shows the world instead

`clip_end` is the far end of the range the camera sees directly. The Blender manual calls it "The interval in which objects are directly visible". A camera ray that hasn't hit anything by that distance counts as a miss, so the pixel gets the world background. Ground beyond 4 km vanished, and the sky shader filled the gap. This scene used Blender's Nishita sky with the sun 1.6° up, and with this scene's settings that sky is almost black below the horizon.

The September renders are gone, so today I re-rendered the final scene on this Raspberry Pi 5 (Blender 4.3.2, Cycles on the CPU, last frame, at 25% size) with `clip_end` set back to 4000:

```
clip_end  rows 99-124   row 110 RGB (avg)
60000     haze over fog          187, 160, 144
4000      world below horizon     56,  10,   0
```

A 26-row strip at 25% size is about 104 rows of the full 1920. Outside that strip, only 360 scattered pixels moved, by 12 levels at most.

## The band's height is trigonometry

To check that it really is the clip distance, I built a plain test scene: a flat ground plane 60 km across, a camera 158 m above it looking dead level, the same 50 mm lens and the same portrait 1080×1920 frame. The ground at distance `d` appears below the horizon by:

```
rows = f_px × height / d

f_px = 1920 × 50 / 36 = 2667 px
       (36 mm sensor on the long side)

d = 30000 m  ->  14 px   (edge of the plane)
d =  4000 m  -> 105 px
```

At 25% size the horizon is row 240, so ground at 4 km should start at row 266.3. Reading the depth pass down the centre column with `clip_end = 4000`:

```
row 244   1e+10    <- would be 23410 m
row 264   1e+10    <- would be 4299 m
row 266   3974.93
row 268   3695.98
```

Everything farther than 4000 m reads as sky. The first ground row is 266. If your band's height matches `f_px × height / clip_end`, you've found the cause.

## The sky's depth is 1e10, whatever clip_end says

That `1e+10` is the value the depth (Z) pass gives anything the camera ray didn't hit. It isn't `clip_end`. With `clip_end = 60000`, every sky pixel in both scenes read exactly 10,000,000,000. The manual describes the pass as "distance to any visible surfaces" and doesn't say what the sky gets.

That number matters for the second fix in my notes. The shot's aerial haze is done in the compositor. The Mist pass goes through a colour ramp capped at 0.28, then gets multiplied by a depth mask so the sky doesn't get hazed. The sky's Mist value is 1.0, the same as the farthest ground, so the Mist pass alone can't tell them apart. The final build has:

```python
zlt.operation = 'LESS_THAN'
zlt.inputs[1].default_value = 1.0e7   # only the sky (depth 1e10) is excluded
```

## A mask at 3000 m leaves the far ground un-hazed

Before that, the mask was `Depth < 3000`. My notes say it "left distant geometry un-hazed as a dark band". Ground past 3 km fails the test, so it gets zero haze and stays its raw dark colour, while nearer ground gets the warm haze. The same trigonometry puts 3000 m at row 275.1 in the test scene, and comparing the 3000 and 1e7 versions:

```
rows 244-274 darker with Depth < 3000
red channel, row average:
row 244   142 -> 127
row 274   136 -> 115
```

Anything between real geometry and 1e10 separates the two. 1e7 is 10,000 km, well past anything in a landscape and well below the sky.

## Under fog, 1e10 doesn't only mean sky

The comment in that excerpt, "only the sky (depth 1e10) is excluded", is wrong for this scene. In today's depth probe of the final frame, 80% of the pixels read 1e10, including rows that are clearly the fog sea and the ground under it. I added a fog slab to the flat test scene, and 99.6% of the frame went to 1e10.

The manual has a note that fits: "The Z pass only uses one sample." If that one sample scatters inside the fog before reaching a surface, there's no surface distance to record. I haven't confirmed that in Blender's source.

The result is that `Depth < 1e7` doesn't only exclude the sky in this shot. It also drops most of the fogged sea from the haze. Re-rendering the final scene with 3000 against 1e7 changed nothing on frame 105, and under 1% of the pixels on frames 180 and 240 (1,112 and 533 of 129,600). My notes don't say which version of the scene showed the dark band in September. I could only reproduce it in the fog-free test.

## Check clip_end before the world settings

- **A band of sky below the horizon is usually `clip_end`.** Check the camera's clip distance against the farthest ground before touching the world. The band's height in rows is `f_px × camera height / clip_end`.
- **Mask the sky at 1e10, not at a scene distance.** In Cycles a missed ray reads 1e10 in the depth pass. A threshold like 1e7 separates sky from geometry (without volumes). A threshold like 3000 cuts the far ground out with it.
- **Check what else reads 1e10.** Volumes can leave pixels with no depth at all. Look at the depth pass's values before trusting a mask built on it.

## Sources

- My Animations project notes from 29 September 2026, and the scene's build script (`build_blend.py`) from the same day.
- Today's tests on this Raspberry Pi 5: Blender 4.3.2, Cycles on the CPU. The final scene was re-rendered at clip_end 4000 and 60000 and with both depth masks, alongside a flat-ground test scene. Depth values come from float EXR renders.
- Blender manual, [Cameras](https://docs.blender.org/manual/en/4.3/render/cameras.html): Clip Start and End.
- Blender manual, [Render passes](https://docs.blender.org/manual/en/4.3/render/layers/passes.html): the Z and Mist passes.
