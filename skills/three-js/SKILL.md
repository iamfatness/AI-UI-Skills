---
name: three-js
description: "Build, animate, and debug Three.js web scenes. Use for cameras, render loops, glTF, animation clips, picking, lighting, and GPU resource lifetime."
---

# Three.js

1. Read the installed Three.js revision and existing renderer choice. Import core and addons from the same installed version. Preserve project conventions for color management, output, and lighting.
2. Keep a single render loop, use delta seconds for `AnimationMixer.update`, and update camera aspect and projection when resized. Use canvas-relative pointer coordinates for `Raycaster` picking.
3. Check loader completion before accessing assets. On teardown stop the loop and dispose owned geometries, materials, textures, controls, and renderer as appropriate. Preserve shared resources while other owners use them.
4. Test the scene with the deployed asset paths and expected device sizes. Check missing maps, animation playback, and repeated mount and teardown.

## References

- [Upstream repository](https://github.com/mrdoob/three.js)
- [Project documentation](https://threejs.org/docs/)
