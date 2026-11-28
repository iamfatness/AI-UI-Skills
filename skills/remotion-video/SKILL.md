---
name: remotion-video
description: "Build, preview, and render React videos in Remotion. Use for compositions, frame-based animation, timelines, media, captions, and render issues."
---

# Remotion

1. Inspect the composition ID, dimensions, fps, duration, and input props before editing. Use the existing registered root and surface variable duration through composition metadata where appropriate.
2. Convert seconds to frames at the composition FPS. Use `useCurrentFrame()`, `interpolate()` with explicit extrapolation, and `spring({frame, fps, config})`. Inside a `Sequence`, reason about frame numbers relative to its start.
3. Keep rendering deterministic. Use bundled assets through `staticFile()` when appropriate, and stabilize any data or randomness across preview and render. Follow the installed version's media APIs and keep Remotion packages aligned.
4. Preview with the project's Studio command. Render a still at each important transition and a short video segment containing audio or video assets. Check the first and final visible frames at the target FPS and resolution.

## References

- [Upstream repository](https://github.com/remotion-dev/skills)
- [Project documentation](https://www.remotion.dev/docs/)
