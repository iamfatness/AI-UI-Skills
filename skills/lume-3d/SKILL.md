---
name: lume-3d
description: "Build declarative 3D web scenes with Lume custom elements. Use for lume-scene, cameras, lights, geometry, and framework integration."
---

# Lume

1. Inspect which Lume release and registration mechanism the project uses. Register custom elements client-side before depending on their APIs and keep JSX typing consistent with the framework.
2. Compose the scene from `lume-scene` and documented child elements such as `lume-box`. Check the difference between scene coordinates and CSS layout, including `size`, `position`, alignment, and camera placement.
3. Use the renderer and lighting setup appropriate to the chosen materials. Use documented element properties for reactive updates and remove application-owned listeners or frame tasks on unmount.
4. Verify custom-element upgrades, scene size, camera framing, console errors, and resize behavior on the target browser.

## References

- [Upstream repository](https://github.com/lume/lume)
- [Project documentation](https://lume.io/)
