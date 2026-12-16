---
title: "MPFB2 said 'NoneType' is not subscriptable. It wasn't enabled."
description: "Scripting MPFB2 in Blender 4.3 failed with a TypeError that never mentions the add-on. The extension was installed but not enabled, and MPFB had already printed the real cause."
date: 2026-12-15
category: tech
tags: ["blender", "python", "raspberry-pi", "debugging"]
draft: false
---

On 30 September I was scripting MPFB2, the MakeHuman add-on for Blender, to give a character real skin and hair from the MakeHuman asset packs. Every call that reached MPFB's services died with the same error, and the error never mentions MPFB:

```
TypeError: 'NoneType' object is not subscriptable
```

The note I wrote that night has the cause: "MPFB2 extension was NOT enabled in the running Blender". It was installed, and its files were on disk, but it wasn't enabled. Today I reproduced the error on the same Pi to see why it fails this way, and why the message is so unhelpful.

## The error reproduces headless in four lines

The setup is unchanged since September: Blender 4.3.2 from Debian (`4.3.2+dfsg-2`) on a Raspberry Pi 5, and MPFB 2.0.17 installed as a Blender extension in the `user_default` repository. My saved preferences have the extension switched off. I checked that in a plain `blender -b` run, where `"bl_ext.user_default.mpfb" in bpy.context.preferences.addons` printed `False`.

Trimmed from my test script `t1.py` (the real one wraps this in a try/except, so the traceback points at line 5):

```python
import importlib
m = "bl_ext.user_default.mpfb"
hs = importlib.import_module(m + ".services.humanservice").HumanService
body = hs.create_human()
```

Run with `blender -b --factory-startup --python t1.py`, it never gets as far as `create_human`. Here is the output, with the importlib frames cut:

```
The 'bl_ext.user_default.mpfb' addon does not exist!?
Could not read preference mpfb_user_data
Traceback (most recent call last):
  File "/tmp/mpfbrun/t1.py", line 5, in <module>
    hs=importlib.import_module(m+".services.humanservice").HumanService
  ...
  File ".../extensions/user_default/mpfb/services/__init__.py", line 5, in <module>
    from .logservice import LogService
  File ".../extensions/user_default/mpfb/services/logservice.py", line 18, in <module>
    _MPFBHOME: str = os.path.join(_BPYHOME, MPFB_CONTEXTUAL_INFORMATION["__package_short__"])
TypeError: 'NoneType' object is not subscriptable
```

The import itself fails, so nothing in MPFB ever runs.

## A package can be imported without being registered

Python can import `bl_ext.user_default.mpfb` whether or not Blender has enabled it, because the extension repository is already on the import path. Importing runs the package's module-level code. It does not run `register()`, which is the function Blender calls when you enable an add-on.

MPFB keeps a small dictionary of facts about itself, such as which package name it was loaded under. Under the extension system that name includes the repository, so it can't be hard-coded. In `mpfb/__init__.py` the dictionary starts out empty:

```python
MPFB_CONTEXTUAL_INFORMATION = None
```

It is only filled in inside `register()`:

```python
global MPFB_CONTEXTUAL_INFORMATION
MPFB_CONTEXTUAL_INFORMATION = dict()
MPFB_CONTEXTUAL_INFORMATION["__package__"] = str(__package__)
MPFB_CONTEXTUAL_INFORMATION["__package_short__"] = str(__package__).split(".")[-1]
```

`services/logservice.py` reads it at import time, on line 18, to work out where to write its logs. If nothing called `register()`, that line subscripts `None`, and the result is the TypeError.

## MPFB printed the real cause two lines earlier

The two lines above the traceback are the useful ones. Just before line 18, `logservice.py` tries to read a preference:

```python
try:
    _OVERRIDDEN_HOME = get_preference("mpfb_user_data")
except:
    print("Could not read preference mpfb_user_data")
```

`get_preference` looks the package up in Blender's enabled add-ons. When it isn't there, it prints `The '...' addon does not exist!?` and raises `ValueError("I don't seem to exist")`. The bare `except:` swallows that ValueError and prints a milder message, and the code carries on into the line that crashes. So the right diagnosis did reach the console, but the exception you see is a different one.

My September note records only the TypeError. Anything that shows you just the exception, and not the console output, shows you the same.

## The fix is one line before anything else

Enable the extension first, then import:

```python
import bpy, importlib
m = "bl_ext.user_default.mpfb"
bpy.ops.preferences.addon_enable(module=m)
hs = importlib.import_module(m + ".services.humanservice").HumanService
body = hs.create_human()
```

Under the same `blender -b --factory-startup` run, this printed `ENABLED True` and created the default human with 19,158 vertices in under a second (0.5 s on my run). It also recovers inside a session that already hit the error: I ran the failing import, then `addon_enable`, then the same import again in the same process, and the third step worked and produced the same 19,158-vertex body.

`addon_enable` here doesn't save anything. My preferences still list MPFB as disabled afterwards. Every fresh Blender, and every `-b` run, needs that line again.

## Asset packs go in the extension's own folder

The other thing to get right is where the MakeHuman asset packs go. Not next to the code, and not directly under Blender's config folder: under the extension system, MPFB asks Blender for its own user folder (`locationservice.py:29` calls `bpy.utils.extension_path_user`). On this Pi the two paths are:

```
resource_path('USER')    ~/.config/blender/4.3
extension_path_user(m)   ~/.config/blender/4.3/extensions/.user/user_default/mpfb
```

`LocationService.get_user_data()` returns the `data` folder inside the second one. That is where the packs went in September. Today it holds 23 skins, 25 hair assets, 14 eyebrow sets and 5 eyelash sets, which `du` puts at 100, 232, 40 and 11 MB. Blender's API page gives the reason for the separate folder: the extension's own directory "is cleared each upgrade".

With the extension enabled, `HumanService.set_character_skin(mhmat, body, skin_type="MAKESKIN")` with one of those skins took the body from 0 material slots to 7: body, nipple, lips, fingernails, toenails, ears and genitals.

## What I'd tell myself in September

- If an add-on's code fails with an error that has nothing to do with what you asked for, check that it's enabled: `module in bpy.context.preferences.addons`.
- Call `bpy.ops.preferences.addon_enable(module=...)` at the top of every script that uses an extension. It isn't saved, and `-b` starts with whatever your preferences say.
- Read the printed lines above a traceback. A bare `except:` can turn the real error into a print.
- Extension data lives in `extension_path_user`, not next to the code.

## Sources

- My Animations project history note from 30 September 2026 (the MPFB skin and hair session).
- Today's tests on this Raspberry Pi 5: Blender 4.3.2, MPFB 2.0.17, `blender -b --factory-startup`, scripts in `/tmp/mpfbrun`. Source line numbers are from the installed MPFB 2.0.17.
- Blender API, [bpy.utils](https://docs.blender.org/api/4.3/bpy.utils.html): `extension_path_user`.
- Blender manual, [Add-ons as extensions](https://docs.blender.org/manual/en/4.3/advanced/extensions/addons.html): the `bl_ext.{repository_module_name}` module name.
