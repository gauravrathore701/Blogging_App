---
title: "MPFB2's obj.data is not the body you see. Read the evaluated mesh."
description: "Clothes grown from an MPFB2 body picked up hidden MakeHuman helper geometry. obj.data still holds the helpers, and it doesn't hold the body shape either. The evaluated mesh has neither problem."
date: 2026-12-16
category: tech
tags: ["blender", "python", "raspberry-pi", "debugging"]
draft: false
---

On 29 September I was building clothes for a character straight from an MPFB2 body (the MakeHuman add-on for Blender): keep the body's polygons inside a height band, push them out along the normals, thicken them. The garments came out with stray patches of geometry in them that were not part of the visible body. The note I wrote that night has the fix: build from `obj.evaluated_get(depsgraph).to_mesh()`, not `obj.data`, because "the raw mesh still contains MakeHuman helper geometry".

Today I re-ran it on the same Pi to measure the gap. The helper geometry is real, and `obj.data` turned out to be wrong in a second way my note never mentions.

## obj.data has 5,778 vertices the rendered body doesn't

The setup is the one from [my last MPFB post](/blog/posts/mpfb2-nonetype-until-enabled/): Blender 4.3.2 on a Raspberry Pi 5, MPFB 2.0.17 as an extension, run headless with `blender -b --factory-startup`. This script makes a default human and compares the two meshes:

```python
import bpy, importlib
m = "bl_ext.user_default.mpfb"
bpy.ops.preferences.addon_enable(module=m)
HS = importlib.import_module(m + ".services.humanservice").HumanService
for o in list(bpy.data.objects):
    bpy.data.objects.remove(o, do_unlink=True)
body = HS.create_human()
raw = body.data
dg = bpy.context.evaluated_depsgraph_get()
ev = body.evaluated_get(dg).to_mesh()
for md in body.modifiers:
    print("modifier:", md.name, md.type, "keeps group", repr(md.vertex_group))
print("obj.data  verts", len(raw.vertices), "polys", len(raw.polygons))
print("evaluated verts", len(ev.vertices), "polys", len(ev.polygons))
names = {g.index: g.name for g in body.vertex_groups}
def helper_groups(mesh, p):
    return {names[g.group] for i in p.vertices
            for g in mesh.vertices[i].groups
            if names[g.group].startswith("helper-")}
W = body.matrix_world
lo, hi = 0.0, 0.577          # boot band, metres above the floor
band = [p for p in raw.polygons if lo <= (W @ p.center).z <= hi]
bad = [p for p in band if helper_groups(raw, p)]
print("obj.data boot band:", len(band), "polys,", len(bad), "touch",
      sorted(set().union(*(helper_groups(raw, p) for p in bad))))
z = lambda vs: max(v.co.z for v in vs) - min(v.co.z for v in vs)
print("height  obj.data %.3f m  evaluated %.3f m"
      % (z(raw.vertices), z(ev.vertices)))
```

Its output:

```
modifier: Hide helpers MASK keeps group 'body'
obj.data  verts 19158 polys 18486
evaluated verts 13380 polys 13378
obj.data boot band: 4415 polys, 1266 touch ['helper-skirt', 'helper-tights']
height  obj.data 1.695 m  evaluated 1.659 m
```

`obj.data` has 5,778 vertices the rendered body doesn't have. A band from the floor up to 0.577 m picks up 1,266 polygons that belong to the skirt and tights helpers. That's the kind of patch that ended up in my September clothes.

## The helpers are hidden by a modifier, not deleted

MakeHuman's base mesh carries extra geometry in vertex groups named `helper-*`: eyes, teeth, tongue, eyelashes, hair, a skirt, tights and the genitals. The default MPFB human has 152 vertex groups, and the helper ones are big. `helper-tights` alone is 2,674 vertices, `helper-skirt` 720, `helper-hair` 428.

MPFB doesn't remove them. `create_human()` in `services/humanservice.py` adds a modifier that hides them:

```python
if mask_helpers:
    modifier = basemesh.modifiers.new("Hide helpers", 'MASK')
    modifier.vertex_group = "body"
```

The Blender manual says a Mask modifier shows the "vertices belonging to the selected vertex group" and "hides vertices with weights less than or equal to" the threshold, which is 0.0 here. The viewport and the renderer show the masked result, but `obj.data` is the mesh before any modifier runs, so a script reading it sees everything.

## obj.data also doesn't have the body shape

This part wasn't in my notes. MPFB applies the body settings (gender, age, weight, height and the rest) as shape keys. The default human has 9 shape key blocks. `obj.data.vertices[i].co` is the Basis shape, before any of them apply. On the default body they barely change the height: obj.data's own body vertices span 1.666 m against 1.659 m evaluated, and the 1.695 m above also counts helpers hanging 2.7 cm below the floor.

With the body settings I used in September, the gap is much bigger. The evaluated mesh is 1.841 m tall, which matches the height in my note, while `obj.data` stays at 1.695 m. The vertex that moves most is 18.5 cm away from where it renders. A height band cut from `obj.data` on that body follows the wrong body as well as including the helpers.

## The fix is the evaluated mesh

The evaluated object has the modifier stack and the shape keys applied. Blender's own Depsgraph API example says it: "For mesh objects the object.data will be a mesh with all modifiers applied."

```python
dg = bpy.context.evaluated_depsgraph_get()
obj_eval = body.evaluated_get(dg)
mesh = obj_eval.to_mesh()
# ... read mesh.vertices / mesh.polygons ...
obj_eval.to_mesh_clear()
```

`to_mesh()` gives a temporary mesh that the object owns. The API page says to free it with `to_mesh_clear()`, and the result "cannot be used by objects from the main database", so copy what you need into a new mesh, as the garment code does with `from_pydata`.

## Two of my September notes didn't hold up

My note had two more gotchas. Neither reproduced today.

- **"The `body` vertex group does not cover every skin vertex."** Today every vertex in `body` has weight 1.0, and the raw polygons whose vertices are all in `body` number 13,378, exactly the evaluated mesh. The `body` group is what the Mask keeps. Filtering on it is equivalent to the modifier, as long as you use evaluated positions. I don't know what went wrong in September. My guess is that the filter was combined with `obj.data` positions, but nothing in the note shows that.
- **"An all-vertices test drops every polygon touching the band edge and punches holes through the garment."** Testing whether every vertex of a polygon is inside the band, instead of its centre, drops the polygons along the band's edges. On the September body that's 1,018 polygons down to 918 for the top, 542 to 502 for the shorts and 2,726 to 2,642 for the boots. I checked every boundary loop of the result, and in both versions they're only the band's top and bottom edges and the side cuts. There were no holes inside the garment. The centre test still gives the cleaner edge, but I can't back the "holes" wording.

## What I'd tell myself in September

- In MPFB2, `obj.data` is the raw MakeHuman base mesh: 19,158 vertices including hidden helpers, in the Basis shape. What renders is 13,380 vertices with the body shape applied.
- Read geometry through `evaluated_get(depsgraph).to_mesh()`, and free it with `to_mesh_clear()`.
- If a script result looks wrong on an MPFB body, print `len(obj.data.vertices)` next to the evaluated count first.

## Sources

- My Animations project history note and garment script from 29 September 2026.
- Today's tests on this Raspberry Pi 5: Blender 4.3.2, MPFB 2.0.17, `blender -b --factory-startup`. The `create_human()` excerpt is from the installed MPFB 2.0.17.
- Blender API, [bpy.types.Object](https://docs.blender.org/api/4.3/bpy.types.Object.html): `to_mesh` and `to_mesh_clear`.
- Blender API, [bpy.types.Depsgraph](https://docs.blender.org/api/4.3/bpy.types.Depsgraph.html): the evaluated object example.
- Blender manual, [Mask modifier](https://docs.blender.org/manual/en/4.3/modeling/modifiers/generate/mask.html).
