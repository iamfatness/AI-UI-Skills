---
name: animejs
description: "Animate DOM, SVG, or JavaScript targets with Anime.js. Use for coordinated timelines, staggered animation, SVG effects, and version migrations."
---

# Anime.js

1. Read the package version first. For v4 use named APIs such as `animate(targets, options)` and `createTimeline()` where appropriate. In v3, follow the existing `anime({targets, ...})` and `anime.timeline()` patterns.
2. Use one timeline for phases with deliberate offsets and `stagger` for ordered groups. Verify the easing option and timeline syntax in docs for the installed major version.
3. Scope selectors or pass explicit elements. Preserve initial styles, and use the version's cancellation or scope cleanup when the owning UI unmounts.
4. Check interruptions, loop boundaries, reduced-motion behavior, and SVG transform origins in the browser.

## References

- [Upstream repository](https://github.com/juliangarnier/anime)
- [Project documentation](https://animejs.com/documentation/)
