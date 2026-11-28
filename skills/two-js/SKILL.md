---
name: two-js
description: "Create animated two-dimensional vector scenes with Two.js. Use for shapes, groups, SVG import, and SVG, Canvas, or WebGL renderer choice."
---

# Two.js

1. Create the scene in the existing host with `new Two(options).appendTo(host)` and choose the renderer the project needs. Reuse shapes and groups across frames.
2. Build shapes using `makeCircle`, `makeRectangle`, paths, or loaded SVG groups. Update translations and rotations on nodes in the `update` event and start playback once with `play()`.
3. For static drawings call `update()` after scene changes. Unbind owned handlers, pause animation, and remove the renderer element when discarding the scene.
4. Check resize, path alignment, and appearance using the actual renderer. For SVG import, check transforms and supported style attributes.

## References

- [Upstream repository](https://github.com/jonobr1/two.js)
- [Project documentation](https://two.js.org/docs/)
