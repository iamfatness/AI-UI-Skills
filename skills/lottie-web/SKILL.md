---
name: lottie-web
description: "Integrate and debug exported After Effects animations with lottie-web. Use for Bodymovin JSON, segment playback, renderer choice, and asset path issues."
---

# Lottie Web

1. Inspect the export and linked assets. Call `loadAnimation` with a mounted `container`, a supported `renderer`, and either `path` or `animationData`.
2. Retain the returned animation instance to drive playback, `goToAndStop`, or `playSegments`. Verify where the caller intends frames versus milliseconds and wait for the relevant load event before acting on asset readiness.
3. Attach handlers to the owned instance and call `destroy()` on teardown. Check JSON and asset network requests, exported feature support, and renderer differences when visuals are missing.
4. Test loading from the deployed base path, segment boundaries, remounts, and reduced-motion handling.

## References

- [Upstream repository](https://github.com/airbnb/lottie-web)
- [Project documentation](https://github.com/airbnb/lottie-web/wiki)
