---
title: "Eevee's bokeh did nothing, and the arithmetic agreed"
description: "A 58 mm lens at f/1.0 blurs the far distance by about 6 pixels. I worked that out after Blender ignored my bokeh setting, then found the compositor follows the same rule."
date: 2026-12-13
category: tech
tags: ["blender", "rendering", "debugging", "math"]
draft: false
---

In October I was matching a Blender landscape shot to a reference frame from a short anime-style clip. In the reference, the grass at the front and the sea stacks a few kilometres out are both soft. My render had sharp sea stacks. The camera had a 58 mm lens at f/1.0, focused at 30 m, and turning on Eevee's jittered bokeh (`scene.eevee.use_bokeh_jittered`) changed nothing. My notes from that day record the result in one line:

```
v10  54.6 s   sea ate the frame, jittered bokeh did nothing
```

The setting worked fine. A real 58 mm lens at f/1.0 just can't blur something kilometres away by more than a few pixels, so there was almost nothing for it to show.

## Six pixels is all f/1.0 gives at infinity

A point that is out of focus lands on the sensor as a small disc instead of a point. That disc is called the circle of confusion. For a point very far away, with the lens focused at distance `s`, its diameter on the sensor is:

```
c = f² / (N × (s − f))

f = 0.058 m   (58 mm focal length)
N = 1.0       (f/1.0)
s = 30 m      (focus distance)

c = 0.058² / (1.0 × 29.942) = 0.000112 m
  = 0.112 mm on the sensor
```

Blender's default sensor is 36 mm wide and the render was 1920 pixels wide, so:

```
0.112 mm / 36 mm × 1920 px = 6.0 px
```

Six pixels of blur, and that's the most anything behind the focus point can get. A sea stack 2 km away gets nearly the full 6 px, and so does the sky. On a 1080p frame that's a slight softening, nowhere near the smeared look in the reference.

On the day, my notes worked it out a rougher way, as `(0.058 / 30) × 3216 = 6.2 px`. The 3216 was pixels per radian across the whole frame. The formula above gives 6.0, so the old figure was a little high but the conclusion is the same.

To get about 60 px at infinity from that lens you'd need f/0.1. That's an aperture 58 cm wide on a 58 mm lens.

## A wall 26 km away agrees

The original renders are gone, so today I rebuilt the test in Blender 4.3.2 on this Raspberry Pi 5. Eevee won't start headless here (it stops with `Couldn't find current GLX or EGL context`), so I used Cycles on the CPU. The arithmetic doesn't depend on the renderer.

The scene has the same camera (58 mm, 36 mm sensor, 1920×1080, focused at 30 m) and one white emissive wall 26 km away, whose left edge sits on the centre line of the frame. The world is black. A perfectly sharp edge goes from black to white in a pixel or two. An edge blurred by a 6 px disc takes about 6 px. So I rendered the edge and measured how many pixels it takes to climb from 1% to 99% brightness along the middle row:

```python
cd = bpy.data.cameras.new("Cam")
cd.lens = 58; cd.sensor_width = 36
cd.clip_end = 60000.0
cd.dof.focus_distance = 30.0
cd.dof.use_dof = True
cd.dof.aperture_fstop = 1.0
...
p.location = (10000, 26000, 0)  # wall, 26 km out
```

```
setup              edge width (1% to 99%)
no depth of field  2 px
lens f/1.0         5–6 px
lens f/0.1         56 px
```

The 2 px with depth of field off is Blender's pixel filter. At f/1.0 the edge widens to 5 or 6 px, the same as the arithmetic. At f/0.1 it's 56 px against a predicted 60, and the edge's faint outer pixels fall below my 1% cut-off.

## The compositor uses the same lens

On 6 October, after the bokeh setting failed, I turned the camera's depth of field off and moved the blur into the compositor. It went in a Defocus node, fed the render's depth (Z) pass:

```python
dfc = CompositorNodeDefocus
dfc.use_zbuffer = True
dfc.f_stop = 1.35      # blur strength, not a real f-number
dfc.blur_max = 32.0
dfc.bokeh = 'HEPTAGON'
# RLayers.Image -> Defocus.Image ; RLayers.Depth -> Defocus.Z
```

The comment in that excerpt is wrong. The node's `f_stop` is a real f-number. Blender 4.3.2 describes it this way:

```
Amount of focal blur, 128 (infinity) is perfect focus,
half the value doubles the blur radius
```

The Defocus node takes the scene camera's focal length and focus distance, and its `f_stop` acts as that camera's aperture. I ran the same 26 km edge through it today:

```
Defocus f_stop  measured  predicted
1.35            6 px      4.4 px
1.0             6 px      6.0 px
0.78            8 px      7.7 px
0.30            18 px     20 px
```

At f_stop 1.0 the compositor gives the same 6 px as the camera. Halving the f-number roughly doubles the blur, as the description says. The 1.35 row reads high because my edge measurement is only good to about ±2 px, so 1.35 and 1.0 both land on 6. My notes also say `f_stop 0.30 / blur_max 56` "smeared the entire frame". That fits the formula too. Blur grows much faster for things close to the lens than for far ones, so at an f-number that low the near ground goes soft long before the horizon does.

The next day my notes reached the same conclusion: "Defocus alone gives ~6 px at infinity and is useless here."

## The final look is a faked blur with a depth mask

The look the reference had can't come from a 58 mm lens, so the final build fakes it. The Defocus node stays (at f_stop 0.78, which is about 8 px). After it come two ordinary blurs, each mixed in by a depth mask:

```python
# far: fade in a 14 px blur from 350 m to 2100 m
fblur.filter_type = 'FAST_GAUSS'
fblur.size_x = fblur.size_y = 14
fmask.inputs['From Min'].default_value = 350.0
fmask.inputs['From Max'].default_value = 2100.0

# near: a 22 px blur, sharp at 42 m, fully soft at 9 m
nblur.size_x = nblur.size_y = 22
nmask.inputs['From Min'].default_value = 42.0
nmask.inputs['From Max'].default_value = 9.0
```

A Map Range node turns the depth pass into a 0-to-1 mask, and a Mix node uses it to blend the sharp and blurred images. The reversed range on the near mask (42 down to 9) makes it go soft as things get closer, so no invert node is needed. With these, the sea stacks are 14 px soft and the sharp band sits on the clifftop lip.

One thing to watch if you test this the way I did. My first test runs today used a render border cropped to a small strip in the middle of the frame, to save time. Defocus blurred nothing at all there: the edge stayed 2 px even at f_stop 0.30. The same settings on the full frame gave 18 px. I didn't look into why, so test Defocus on a full frame.

## Work out the pixels before you render

- **Do the arithmetic before rendering.** Blur in pixels at infinity is `f² / (N × (s − f))`, divided by the sensor width and multiplied by the image width. If that number is small, no depth-of-field setting will change the picture.
- **Remember that Defocus uses the same lens.** Its `f_stop` is the camera's aperture, so it can't give you more blur than a real lens would without an f-number no real lens has.
- **Use a depth mask for a stylised look.** A Map Range on the depth pass and a plain blur let you choose exactly where the softness starts and how strong it is, and that's the control a stylised shot needs.

## Sources

- My Animations project notes from 6 and 7 October 2026, and the scene's build script (`build_scene.py`) from 7 October.
- Today's tests on this Raspberry Pi 5: Blender 4.3.2, Cycles on the CPU, edge widths measured on the rendered PNGs.
- The `f_stop` description quoted above comes from Blender 4.3.2's own property text (`CompositorNodeDefocus.f_stop`).
- Blender manual, [Defocus node](https://docs.blender.org/manual/en/4.3/compositing/types/filter/blur/defocus.html): F-Stop "controls the amount of focal blur in the same way as a real camera".
- Blender manual, [Cameras: depth of field](https://docs.blender.org/manual/en/4.3/render/cameras.html).
