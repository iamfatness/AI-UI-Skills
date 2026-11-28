---
name: konva-canvas
description: "Build and debug interactive 2D canvas editors with Konva or react-konva. Use for scene graphs, hit testing, dragging, transforms, and image export."
---

# Konva

1. Map stage, layers, groups, and shapes before changing interaction code. Keep persistent editor state separate from transient pointer feedback and keep the existing vanilla or React ownership model.
2. Convert pointer coordinates through the inverse absolute transform for zoomed or nested nodes. `Transformer` resizing changes scale, so normalize it into stored geometry only when the project's data model calls for it.
3. Use layer redraw and caching selectively. Destroy removed imperative nodes and remove listeners. Wait for images to load before export and verify cross-origin assets allow canvas readback.
4. Exercise selection, drag, resize, zoom, touch, and PNG export from the normal UI. Check undo or saved-state behavior if the app supports it.

## References

- [Upstream repository](https://github.com/konvajs/konva)
- [Project documentation](https://konvajs.org/docs/)
