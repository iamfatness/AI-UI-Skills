---
name: proton-particles
description: "Create particle effects with drawcall/Proton. Use for emitters, spawn rates, particle lifetimes, forces, Canvas or WebGL renderers, and effect performance."
---

# Proton

1. Confirm the package and import shape used by the project. Create one Proton simulation with an emitter and a renderer supported by that version.
2. Configure emission rate and initial properties on the emitter. Use initializers for spawn state and behaviors for properties that change across each particle's lifetime. Start emission explicitly and call `proton.update()` from the host loop.
3. Budget live particles from emission and lifetime, and reuse sprites where possible. Stop emission and detach owned emitters, renderer, and host callbacks when the effect ends.
4. Test burst and continuous emission. Check that particles expire and performance remains stable at the intended effect size and canvas resolution.

## References

- [Upstream repository](https://github.com/drawcall/Proton)
- [Project documentation](https://github.com/drawcall/Proton#readme)
