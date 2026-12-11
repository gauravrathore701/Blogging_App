---
title: "Blender said key \"W\" not found, but the socket was there"
description: "Two KeyErrors from a headless Blender script. The noise node's W input existed but was switched off, and the compositor's Color Ramp has no output called Color."
date: 2026-12-10
category: tech
tags: ["blender", "python", "raspberry-pi"]
draft: false
---

A headless Blender script that builds a short animation on this Pi died twice in a row on socket lookups. My notes from September kept both errors (wrapped to fit):

```
  File "build_blend.py", line 287, in <module>
    wisp.inputs['W'].default_value = dx * 0.1
KeyError: 'bpy_prop_collection[key]:
  key "W" not found'
```

```
KeyError: 'bpy_prop_collection[key]:
  key "Color" not found'
# tree.links.new(mramp.outputs['Color'],
#                mmul.inputs[0])
```

The session log from that day is gone, so today I rebuilt both lookups in a scratch script on the same Blender, 4.3.2 from Debian, run with `blender -b --factory-startup`. Both errors came back word for word. They look like the same mistake, but they have different causes.

## The W socket exists, but a 3D noise node switches it off

`wisp` is a Noise Texture node. A new one starts in 3D mode. Listing its inputs shows `W` is there:

```python
n = nt.nodes.new('ShaderNodeTexNoise')
print(n.noise_dimensions)
print([(s.name, s.enabled) for s in n.inputs])
```

Output, wrapped:

```
3D
[('Vector', True), ('W', False),
 ('Scale', True), ('Detail', True),
 ('Roughness', True), ('Lacunarity', True),
 ('Offset', False), ('Gain', False),
 ('Distortion', True)]
```

The name is `W`, exactly what the script asked for. It's just not enabled. Every other way of asking gets a different answer (results summarised):

```
n.inputs.keys()   -> [..., 'W', ...]
'W' in n.inputs   -> False
n.inputs.get('W') -> None
n.inputs['W']     -> KeyError
n.inputs[1].name  -> 'W'
```

`keys()` lists it, but a lookup by name can't find it. Indexing by position still works, and I could even set `n.inputs[1].default_value` on the disabled socket.

The `W` input only turns on in the modes that use a fourth coordinate. I checked all four (output tidied):

```
1D  W: True   Vector: False
2D  W: False  Vector: True
3D  W: False  Vector: True
4D  W: True   Vector: True
```

So the fix is ordering. Set the mode before touching the socket:

```python
wisp.noise_dimensions = '4D'
wisp.inputs['W'].default_value = dx * 0.1
```

That's how the script reads today: line 293 sets `'4D'` and the `W` lines come after it. I didn't keep the version that failed, so I can't show exactly what line 287 looked like then. On this Blender, though, `inputs['W']` only fails in 2D or 3D mode.

The same thing happens to `Offset` and `Gain`. Both raise a KeyError on the default noise type, and `Offset` appears after switching `noise_type` to `'HETERO_TERRAIN'`.

## Name lookup skips unavailable sockets

The reason is in Blender's Python wrapper for node sockets. `inputs['…']` goes through `find_socket_by_key` in `rna_nodetree.cc` (4.3.2, lines 2334–2355):

```cpp
if (allow_identifier_lookup(node)) {
  LISTBASE_FOREACH (bNodeSocket *, socket,
                    sockets) {
    if (socket->is_available()) {
      if (socket->identifier == key) {
        return socket;
      }
    }
  }
}
LISTBASE_FOREACH (bNodeSocket *, socket, sockets) {
  if (socket->is_available()) {
    if (socket->name == key) {
      return socket;
    }
  }
}
return nullptr;
```

Both passes skip any socket that isn't available. The Noise node's update function marks `W` available only when the dimensions are 1 or 4 (`node_shader_tex_noise.cc`, lines 146–157). The same `is_available()` check is still in Blender's `main` branch today.

The error message doesn't help. "not found" reads like a typo, when the socket is really there but switched off.

## The compositor Color Ramp has no Color output

The second error has a simpler cause. `mramp` was a Color Ramp in the compositor, and the script asked for its `Color` output. The shader editor's Color Ramp has an output called `Color`. The compositor's doesn't:

```
ShaderNodeValToRGB     out: Color, Alpha
CompositorNodeValToRGB out: Image, Alpha
```

Both nodes are labelled "Color Ramp" (`bl_label`), but they are different node types. The compositor one declares its output as `"Image"` (`node_composite_val_to_rgb.cc`, line 33). The shader one declares `"Color"` (`node_shader_color_ramp.cc`, line 33). Code copied from a material node tree into a compositor tree breaks on that one word.

The script now links by position, which works on both:

```python
tree.links.new(mramp.outputs[0],
               mmul.inputs[0])
```

## Print the sockets before you index them

Both errors would have taken seconds with this line, run after any mode change:

```python
print([(s.name, s.identifier, s.enabled)
       for s in node.inputs])
```

If a socket shows `False`, change the mode that enables it first. If the name isn't in the list at all, the node you're holding isn't the one you think it is.

## The BlenderMCP line in the same output is unrelated

With the BlenderMCP add-on enabled, every `blender -b` run prints this before the script starts (wrapped):

```
BlenderMCP: cannot start server in background
mode (blender -b) - commands would never
execute
```

It sits right above the traceback and looks like the cause. It isn't. The add-on just refuses to start its server when `bpy.app.background` is true. Running the same test with `--factory-startup` drops that line and gives the same two KeyErrors.

## Sources

- [`rna_nodetree.cc` at v4.3.2](https://github.com/blender/blender/blob/v4.3.2/source/blender/makesrna/intern/rna_nodetree.cc#L2334-L2355): `find_socket_by_key`.
- [`node_shader_tex_noise.cc` at v4.3.2](https://github.com/blender/blender/blob/v4.3.2/source/blender/nodes/shader/nodes/node_shader_tex_noise.cc#L146-L157): which dimensions enable `W`.
- [`node_composite_val_to_rgb.cc` at v4.3.2](https://github.com/blender/blender/blob/v4.3.2/source/blender/nodes/composite/nodes/node_composite_val_to_rgb.cc#L33): the `Image` output.
- My build script, my September notes, and today's test runs on Blender 4.3.2.
