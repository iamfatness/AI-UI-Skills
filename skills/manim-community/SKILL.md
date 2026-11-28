---
name: manim-community
description: "Author and render mathematical animations in Manim Community Edition. Use for Python scenes, LaTeX, graphs, transforms, camera movement, and render debugging."
---

# Manim Community

1. Confirm the environment uses Manim Community and check `manim --version`. Reuse its renderer, dependency setup, and `manim.cfg` settings.
2. Implement `Scene.construct()` with Mobjects, groups, `self.play`, and `self.wait`. Use axes coordinate conversion for graph-attached elements and choose `Transform` or `ReplacementTransform` based on which object should remain in the scene.
3. Use `ValueTracker` and updaters for continuously derived state. Clear temporary updaters when their scope ends and check LaTeX tooling when adding `MathTex`.
4. Run `manim -ql scene.py SceneName` for a draft. Check legibility and object alignment before rendering at delivery quality.

## References

- [Upstream repository](https://github.com/ManimCommunity/manim)
- [Project documentation](https://docs.manim.community/en/stable/)
