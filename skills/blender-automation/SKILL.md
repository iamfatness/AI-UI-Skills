---
name: blender-automation
description: "Automate Blender scenes and renders with bpy. Use for mesh creation, keyframes, materials, cameras, rendering, and headless exports."
---

# Blender

1. Check the Blender version and project render engine. Use Blender's Python environment for `bpy`. Prefer the data API for edits and use `bpy.ops` where its context requirements are understood.
2. Set up collection, geometry, transforms, camera, lights, and render output explicitly. Use `keyframe_insert` with explicit frame values and match the project's FPS and frame range.
3. Use an output copy when modifying a supplied `.blend`. For unattended runs put options in the intended order, for example `blender -b input.blend --python-exit-code 1 --python script.py`.
4. Render a test frame and inspect camera framing, texture paths, output format, and console logs. Verify any exported asset in its destination application.

## References

- [Upstream repository](https://github.com/blender/blender)
- [Project documentation](https://docs.blender.org/api/current/)
