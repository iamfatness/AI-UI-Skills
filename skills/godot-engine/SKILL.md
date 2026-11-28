---
name: godot-engine
description: "Develop Godot scenes, gameplay, and animations. Use for GDScript or C#, signals, input, physics, AnimationPlayer, AnimationTree, and exports."
---

# Godot

1. Inspect `project.godot` and determine the engine major release before selecting APIs. Follow existing scene ownership, input actions, and script language.
2. For Godot 4 use typed nodes where helpful, connect signals in the existing style, and update physics motion in `_physics_process`. Use `AnimationPlayer` for authored tracks, `AnimationTree` for blending, and scene-tree tweens for procedural transitions.
3. Handle node lifetime when binding signals and tweens. For UI and gameplay transitions, check whether pause behavior and process mode match the intended scene behavior.
4. Run the relevant scene with the matching editor or CLI. Verify input, transitions, and resource imports on the intended export target.

## References

- [Upstream repository](https://github.com/godotengine/godot)
- [Project documentation](https://docs.godotengine.org/en/stable/)
