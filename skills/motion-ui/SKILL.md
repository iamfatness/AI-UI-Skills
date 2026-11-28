---
name: motion-ui
description: "Animate React interfaces or DOM elements using Motion, formerly Framer Motion. Use for gestures, layout transitions, presence, scroll motion, and springs."
---

# Motion for React and JavaScript

1. Identify imports first. Modern React usage is `motion/react`, while existing apps may import `framer-motion`. Plain JavaScript uses the installed `motion` entry point.
2. Use declarative `initial`, `animate`, and `exit` for React state transitions. Keep keyed exiting elements under a persistent `AnimatePresence`. Use `layout` for layout changes and stable `layoutId` values for shared elements.
3. Use motion values for high-frequency updates and check reduced-motion preferences before applying large transforms or scroll effects. Clean up imperative animations when the owning component unmounts.
4. Exercise enter, exit, interruption, and resize in the running app. Verify focus behavior and reduced motion on the same interaction path.

## References

- [Upstream repository](https://github.com/motiondivision/motion)
- [Project documentation](https://motion.dev/docs)
