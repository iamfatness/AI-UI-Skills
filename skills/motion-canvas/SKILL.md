---
name: motion-canvas
description: "Create or debug TypeScript videos with Motion Canvas. Use for generator scenes, JSX nodes, signal tweens, narration cues, and offline export."
---

# Motion Canvas

1. Inspect the `makeProject` configuration and existing `makeScene2D` scenes. Keep TSX and scene imports consistent with the starter and its Vite setup.
2. Create nodes with JSX and use refs when a generator needs to animate a node. Use `yield*` for sequential actions and `all` for simultaneous tweens. Keep units in seconds and bind derived positions to signals where the layout is reactive.
3. Use named time events with `waitUntil` to align narration when the project uses them. Check preview and export with the same configured audio and scene order.
4. Scrub transition boundaries in the editor and export a short slice with the configured exporter. Confirm final node positions and audio alignment.

## References

- [Upstream repository](https://github.com/motion-canvas/motion-canvas)
- [Project documentation](https://motioncanvas.io/docs/)
