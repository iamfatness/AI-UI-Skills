---
name: createjs-tweenjs
description: "Maintain TweenJS animations in CreateJS projects. Use for Tween.get chains, Ease, Timeline, Ticker timing, and EaselJS integration."
---

# CreateJS TweenJS

1. Confirm the existing build and namespace. Follow `createjs.Tween.get(target).to(properties, duration, ease)` for existing CreateJS globals and keep chain order explicit with `wait` and `call`.
2. Identify whether the project uses milliseconds or `useTicks`. Ensure the existing Ticker updates the display stage where required and avoid adding a second tick source.
3. Use the `override` option or scoped cleanup when replacing tweens on a target. Use `Timeline` when several tweens must share playback controls and verify callback behavior when seeking.
4. Test rapid retriggers, pauses, stage redraw, and the expected end state after a sequence.

## References

- [Upstream repository](https://github.com/CreateJS/TweenJS)
- [Project documentation](https://createjs.com/docs/tweenjs/)
