---
name: shifty-tweening
description: "Interpolate JavaScript object state with Shifty. Use for renderer-independent tweens, custom easing, animation controls, and sampled interpolation."
---

# Shifty

1. Read the installed type definitions to confirm the tween callback and promise APIs. Use explicit `from`, `to`, `duration`, and `easing` for one-shot `tween` calls.
2. Apply interpolated state from the render callback to the owning renderer. Use a `Tweenable` when pause, resume, stop, or retargeting belongs to a long-lived component.
3. Use `interpolate` when evaluating a known normalized progress value. Ensure matching numeric keys and use independent state for simultaneous tweens.
4. Check endpoints and easing at a midpoint. Exercise interruption and cancellation so stale completion handlers cannot overwrite a newer state.

## References

- [Upstream repository](https://github.com/jeremyckahn/shifty)
- [Project documentation](https://jeremyckahn.github.io/shifty/doc/)
