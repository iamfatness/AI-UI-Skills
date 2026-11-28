---
name: ola-interpolation
description: "Smooth frequently changing numeric targets with franciscop/ola. Use for pointer tracking, gauges, cursor followers, and live chart values."
---

# Ola

1. Create one persistent `Ola({ x: 0, y: 0 })` state object at setup. Keep consistent numeric keys for all targets.
2. Send new targets through `state.set({ x, y })` from the input handler and sample the interpolated properties in the existing render loop. Keep coordinate conversions and CSS units at the rendering boundary.
3. Handle high-frequency retargeting without recreating the interpolator. Cancel the owning animation frame and remove input listeners at teardown.
4. Test a sudden reversal while the value is moving, repeated targets, and settling at the last input value.

## References

- [Upstream repository](https://github.com/franciscop/ola)
- [Project documentation](https://github.com/franciscop/ola#readme)
