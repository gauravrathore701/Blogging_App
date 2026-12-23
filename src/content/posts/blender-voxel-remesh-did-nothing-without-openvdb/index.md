---
title: "Blender's voxel remesh did nothing on my Pi. Debian's Blender gets OpenVDB on amd64 only"
description: "A Remesh modifier in Voxel mode handed my mesh back untouched. Debian's arm64 Blender has no OpenVDB, and the modifier never says so. Metaballs worked, once I knew their 0.575 radius rule."
date: 2026-12-22
category: tech
tags: ["blender", "python", "raspberry-pi", "debugging"]
draft: false
---

On 29 September I was scripting a scene in Blender on my Raspberry Pi 5: a 210 m giant lying in fog, built from chains of overlapping blobs. Those blobs had to fuse into one body, and the usual tool for that is the Remesh modifier in Voxel mode. It rebuilds a mesh as one closed surface from a grid of voxels, so overlapping parts melt together.

It did nothing. The note I wrote that night says it plainly: "Debian Blender has **no OpenVDB** -> VOXEL remesh silently returns the input mesh." I ended up using metaballs instead.

Today I re-ran it on the same Pi to see exactly how silent it is, and why.

## The modifier hands back the mesh you gave it

The test is two overlapping spheres, radius 1 with centres 1.2 apart, as one mesh. That's 964 vertices in two separate pieces. I added a Remesh modifier in each mode and read the evaluated mesh, headless, with `blender -b --factory-startup`:

```
Blender 4.3.2  openvdb False
           verts  faces  pieces
input        964   1024       2
VOXEL        964   1024       2
SHARP      12896  12978       1
SMOOTH     12896  12978       1
BLOCKS     12896  12978       1
```

Voxel mode returns the input, vertex for vertex: still two spheres and still unfused. Nothing is printed and no exception is raised. The other three modes use a different algorithm (an octree, not OpenVDB), and they all fused the spheres into one piece.

The Voxel Remesh *button* (`bpy.ops.object.voxel_remesh()`, the one in the mesh data panel) does fail loudly:

```
RuntimeError: Error: Voxel remesher failed
to create mesh
```

It's loud, but it doesn't help: nothing in the message says the feature isn't in this build.

## One line tells you: bpy.app.build_options.openvdb

The Blender manual's Remesh page says Voxel mode "Uses an OpenVDB to generate a new manifold mesh". OpenVDB is an optional library, chosen when Blender is compiled. Python can tell you whether your Blender has it:

```python
import bpy
print(bpy.app.build_options.openvdb)  # False here
```

This Blender is the Debian package `4.3.2+dfsg-2`. Debian's build rules for that version switch OpenVDB on for one architecture only:

```make
ifneq (,$(filter $(DEB_HOST_ARCH),amd64))
	SETVDB = ON
else
	SETVDB = OFF
endif
...
		-DWITH_OPENVDB=$(SETVDB) \
```

The Pi 5 is arm64, so it gets `OFF`. The rules file doesn't say why, and I won't guess.

One check is misleading. `ldd /usr/bin/blender` does list `libopenvdb.so.10.0`. But `readelf -d` shows Blender itself doesn't link it. It comes in through OpenImageIO, which does:

```
$ readelf -d /usr/bin/blender | grep NEEDED
  ... [libOpenImageIO.so.2.5]
$ readelf -d \
    /lib/aarch64-linux-gnu/libOpenImageIO.so.2.5 \
    | grep vdb
  ... [libopenvdb.so.10.0]
```

The library is on the system; Blender just wasn't compiled to use it. Check `build_options`, not `ldd`.

## The code path that returns nothing

In the Blender 4.3.2 source, the voxel remesher is wrapped in an `#ifdef`. Without OpenVDB it returns a null mesh (`mesh_remesh_voxel.cc`, lines 258–266, trimmed):

```cpp
#ifdef WITH_OPENVDB
  ...
  return result;
#else
  return nullptr;
#endif
```

The Remesh modifier passes that null straight on, without setting an error on the modifier (`MOD_remesh.cc`, lines 147–150):

```cpp
result = BKE_mesh_remesh_voxel(mesh, rmd->voxel_size,
                               rmd->adaptivity, 0.0f);
if (result == nullptr) {
  return nullptr;
}
```

The modifier stack treats a null result as "no change" and keeps the mesh it already had (`mesh_data_update.cc`, line 576: `if (mesh_next) { ... }`). That's the silent no-op: no new mesh, no error, so the input goes through.

Geometry Nodes handles the same missing library better. Its OpenVDB nodes call a shared fallback that puts an error on the node:

```cpp
params.error_message_add(NodeWarningType::Error,
  TIP_("Disabled, Blender was compiled without OpenVDB"));
```

From Python, a Mesh to Volume → Volume to Mesh chain on a 482-vertex sphere gave 0 vertices, so it fails too. But in the editor the node tells you why. (I only read that message in the source. I didn't open the GUI to see it.)

My own September script had the wrong explanation as well. A comment in it says "voxel Remesh does not evaluate headless here". Headless has nothing to do with it: the code is not in this Blender at all.

## SHARP fused it, but not cleanly

My note also says "SHARP remesh works but leaves holes". I checked the fused output at three octree depths, counting edges with only one face (an open hole) and edges shared by more than two faces (non-manifold):

```
depth  verts   hole edges  >2-face edges
4        624            0              0
6      12896            0             32
8     212656            0            120
```

On this test there are no holes. It isn't clean either: some edges are shared by more than two faces, and the count grows with depth. I didn't record the September remesh settings, so I can't reproduce the holes, and I won't repeat that claim.

## Metaballs fuse, but the surface is 0.575 of the radius

Metaballs aren't meshes. Each element is a field, the fields add up, and Blender draws a surface where the total reaches a threshold. Overlapping elements always fuse, with no OpenVDB needed.

The catch is size. A ball with `radius` 10 doesn't give you a sphere of radius 10. My note says an isolated element's surface radius is "0.5743x its `radius`". The source shows where that comes from (`mball_tessellate.cc`, lines 397–400, comments cut):

```cpp
dist2 = 1.0f - (len_squared_v3(dvec) * ball->rad2);
return (dist2 < 0.0f) ? 0.0f
                      : (ball->s * dist2 * dist2 * dist2);
```

`rad2` is 1/radius², and `s` is the stiffness. With the defaults, stiffness 2.0 and threshold 0.6, the surface sits where 2 · (1 − x²)³ = 0.6. That gives x = √(1 − 0.3^(1/3)) ≈ 0.575. I measured single balls at a fine resolution:

```
radius  surface/radius (max, mean)
1.0     0.5750  0.5749
4.0     0.5750  0.5749
10.0    0.5750  0.5749
```

So the ratio is about 0.575 at any size. It isn't something specific to this build, as my note implied. I didn't record how I got it, so I can't say why it's slightly below the formula. It only depends on threshold and stiffness, so change either and it moves.

In September I also multiplied by 0.66, because neighbouring fields add up and swell the shape. That factor was tuned for that one model's spacing. Measure your own.

One more trap from that night held up. An ELLIPSOID element with any of its sizes set to 0 makes no surface at all:

```
ELLIPSOID size (1, 1, 1)     2448 verts
ELLIPSOID size (1, 1, 0)        0 verts
ELLIPSOID size (1, 1, 0.01)     0 verts
```

The density function divides the position by each size (`dvec[2] /= ball->expz`), so a zero size puts every point infinitely far away. A size of 0.01 also gave nothing at resolution 0.05, but at resolution 0.005 it made 69,064 vertices. For a flat shape, use a small size and a resolution finer than it, never 0.

## What I'd check first next time

- `print(bpy.app.build_options.openvdb)` before using Voxel remesh, Mesh to Volume or anything else built on OpenVDB. On Debian arm64 (the 4.3.2 package) it's `False`.
- If a modifier seems to do nothing, compare `len(obj.data.vertices)` with the evaluated mesh. Identical counts mean it passed the input through.
- For metaballs with the default threshold and stiffness, the surface radius is 0.575 × `radius`. Set `radius = wanted / 0.575`, then adjust for overlap.

## Sources

- My animation project's notes and build script from 29 September 2026.
- Today's tests on this Raspberry Pi 5: Blender 4.3.2 (Debian `4.3.2+dfsg-2`), `blender -b --factory-startup`.
- Debian's [debian/rules for blender 4.3.2+dfsg-2](https://salsa.debian.org/multimedia-team/blender/-/blob/debian/4.3.2+dfsg-2/debian/rules).
- Blender 4.3.2 source on GitHub: [mesh_remesh_voxel.cc](https://github.com/blender/blender/blob/v4.3.2/source/blender/blenkernel/intern/mesh_remesh_voxel.cc), [MOD_remesh.cc](https://github.com/blender/blender/blob/v4.3.2/source/blender/modifiers/intern/MOD_remesh.cc), [mesh_data_update.cc](https://github.com/blender/blender/blob/v4.3.2/source/blender/blenkernel/intern/mesh_data_update.cc), [node_geometry_util.cc](https://github.com/blender/blender/blob/v4.3.2/source/blender/nodes/geometry/node_geometry_util.cc), [mball_tessellate.cc](https://github.com/blender/blender/blob/v4.3.2/source/blender/blenkernel/intern/mball_tessellate.cc).
- Blender manual, [Remesh modifier](https://docs.blender.org/manual/en/4.3/modeling/modifiers/generate/remesh.html) and [Metaball properties](https://docs.blender.org/manual/en/4.3/modeling/metas/properties.html).
- Blender API, [bpy.app](https://docs.blender.org/api/4.3/bpy.app.html): `build_options`.
