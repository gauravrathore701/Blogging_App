---
title: "Scripted Grease Pencil on a Pi 5: the preview and the render disagree three ways"
description: "Ink strokes made in Python looked right in a cairo preview, but Blender on a Pi 5 crashed, drew the ink grey, and filled self-crossing outlines solid, and why."
date: 2026-12-30
category: tech
tags: ["blender", "python", "raspberry-pi", "rendering"]
draft: false
---

In September I made short 2D ink animations on my Raspberry Pi 5 without drawing anything by hand. A Python script generated every stroke into a JSON file. I checked poses in a quick preview drawn with cairo, then built the strokes into a Grease Pencil v3 object in Blender and rendered it headless with the Workbench engine. The preview and the Blender render disagreed in three ways: Blender crashed before drawing anything, then drew black ink as grey, then filled one character's hair as a solid black band across the eyes.

The September notes record what happened and the fixes, but not every detail. So on 30 December I rebuilt each problem as a small test on the same Pi: Blender 4.3.2, Mesa 25.0.7, pycairo 1.27.0, kernel 6.12.75. The outputs below come from those tests. Where only the September notes are the source, I say so.

## Without software OpenGL, Blender aborts before the first frame

The first render died straight away. Today, with no extra environment set, it still does:

```
$ blender -b --python build.py -- noenv
blender: ../src/dispatch_common.c:872:
epoxy_get_proc_address: Assertion `0 &&
"Couldn't find current GLX or EGL
context.\n"' failed.
Aborted   (exit 134)
```

Workbench draws through OpenGL, even in background mode with `-b`. In Blender 4.3.2, the code that sets up drawing (`GHOST_SystemX11.cc`) asks for an OpenGL core context of version 4.6, then 4.5, 4.4 and 4.3, and gives up below that. The Pi 5's own GPU driver tops out at 3.1:

```
$ glxinfo -B | grep 'core profile version'
OpenGL core profile version string:
  3.1 Mesa 25.0.7-2+rpt4
$ LIBGL_ALWAYS_SOFTWARE=1 glxinfo -B \
    | grep 'core profile version'
OpenGL core profile version string:
  4.5 (Core Profile) Mesa 25.0.7-2+rpt4
```

`LIBGL_ALWAYS_SOFTWARE=1` makes Mesa use llvmpipe, which draws on the CPU and offers OpenGL 4.5. My September notes set two variables, `LIBGL_ALWAYS_SOFTWARE=1 GALLIUM_DRIVER=llvmpipe`. Testing each one alone today, only the first matters. `LIBGL_ALWAYS_SOFTWARE=1` by itself renders, and `GALLIUM_DRIVER=llvmpipe` by itself aborts like before.

The notes called this a Grease Pencil problem. It isn't. A test scene with a plain mesh cube and no Grease Pencil aborts with the same assertion. Grease Pencil was simply the first thing that project rendered with Workbench.

The other error in my September notes, `EGL_BAD_MATCH`, only shows up when there is no X display. With `DISPLAY` unset and software rendering on, Blender prints it twice and then saves the frame anyway:

```
$ env -u DISPLAY LIBGL_ALWAYS_SOFTWARE=1 \
    GALLIUM_DRIVER=llvmpipe \
    blender -b --python build.py -- v28707
EGL Error (0x3009): EGL_BAD_MATCH:
Arguments are inconsistent (for example,
a valid context requires buffers not
supplied by a valid surface).
EGL Error (0x3009): EGL_BAD_MATCH: ...
Saved: 'v28707.png'
```

That frame is pixel-for-pixel identical to one rendered with the display set. So the error is noise, not a failure. I don't know whether the September runs had a display set, so I can't say why it printed on every run back then.

## Blender reads colour values as linear, cairo reads them as sRGB

With the crash fixed, the ink came out grey. Both tools take a colour as three numbers from 0 to 1, but they mean different things by them. cairo treats the numbers as sRGB, the values you would see in a hex code. Blender stores Grease Pencil material colours as linear light, and the Standard view transform converts them to sRGB on the way out.

I filled two squares with the same values in both tools and read the centre pixel (0–255):

- fill `0.07` — cairo 17, Blender 76
- fill `(0.004, 0.004, 0.006)` — cairo 1, Blender 13, 13, 18

`0.07` is the sRGB value of `#111`, so cairo draws near-black and Blender draws a mid-grey. The fix in September was the second value, which the build script labels `# linear ~ sRGB #111`. It actually renders as `#0d0d12`, a little darker. To get `#111` exactly, convert with the standard sRGB formula:

```python
def srgb_to_linear(c):
    if c <= 0.04045:
        return c / 12.92
    return ((c + 0.055) / 1.055) ** 2.4

srgb_to_linear(17 / 255)   # 0.0056
```

Each value looks right in one tool and wrong in the other.

## Blender's fill can't handle an outline that crosses itself

The worst gap was the black band. The fill for one character's spiky hair outline crossed over itself. cairo drew it as expected, but Blender drew a solid black band across the character's eyes. The September notes record the band and the fix, but not the exact outline, so I tested two classic self-crossing shapes instead: a five-point star drawn as one line, and a bowtie. I measured each in both tools by counting dark pixels:

- square — cairo 14,400, Blender 14,400, 0 pixels differ
- star — cairo 7,217, Blender 10,282
- bowtie — cairo 8,400, Blender 12,541

cairo draws the star and the bowtie as you'd expect. Blender fills a large wedge of the star solid, and it turns the bowtie's two triangles into one filled "M". As a control, a pentagon through the same five star points, visited in order so the line never crosses, differs only at the edges (cairo 11,682, Blender 11,577).

The reason is in Blender's source. In 4.3.2, `grease_pencil.cc` triangulates each fill with `BLI_polyfill_calc_arena`, and the header of `polyfill_2d.c` says what that function expects:

> An ear clipping algorithm to triangulate single boundary polygons. […] Self-intersections are considered degenerate (resulting triangles will overlap).

Ear clipping assumes a simple polygon, one whose edges never cross. Give it a crossing outline and it still returns triangles, but they can cover areas that are outside the shape. cairo works differently. It never triangulates, and its default fill rule ("winding") decides inside and outside for each pixel, so crossings are handled properly.

The September fix was to redraw the hair as one loop that never crosses: down one side, a zigzag fringe from left to right, up the other side and over the top. A second, smaller case came from a smoothing step. A Catmull-Rom curve through points that were very close together made a tiny loop at a V-shaped tip, so that outline became straight lines instead. After both fixes, the notes say, Blender matched the preview.

## Not every crossing causes a visible problem

To catch these before a long render, the natural tool is a scan that tests every pair of edges in every closed fill outline. My September notes describe such a check, but I couldn't find a script for it in the project. So I wrote one today:

```python
def cross(a, b, c, d):
    o = lambda p, q, r: ((q[0]-p[0])*(r[1]-p[1])
                         - (q[1]-p[1])*(r[0]-p[0]))
    return (o(a, b, c) * o(a, b, d) < 0
            and o(c, d, a) * o(c, d, b) < 0)
```

It flags the star (5 crossings) and the bowtie (1) and passes the square and the pentagon. Then I ran it on the stroke files of the two finished animations:

```
anime-punch: closed fills 3540
             with crossings 201
ramen-trio:  closed fills 27498
             with crossings 975
```

Both animations shipped and looked right, yet hundreds of their fills still cross themselves, at most three or four times each. The worst ones sit on the effects and background layers in anime-punch and on the arms in ramen-trio. The September notes say the arm outlines overlap slightly but render fine. I didn't compare those frames pixel by pixel today. So a count from the scan only points you at outlines worth checking. The real check is rendering one test frame in Blender and comparing it with the preview before starting the full render.

## What I'd do differently, and what I don't know

If I were starting this pipeline again, I'd make three changes:

- Put `LIBGL_ALWAYS_SOFTWARE=1` in the render command from day one, and ignore `EGL_BAD_MATCH` if the frame saves.
- Store colours as sRGB in the generator and convert to linear only in the Blender build script, so the preview and the render get the same input.
- Render one Blender test frame next to the preview before every full render. That is how the band was found.

What I can't recover: the exact hair outline that made the band, and the environment the September renders ran in. The tests above show the same behaviour on the same Pi today, but they are not that original session.
