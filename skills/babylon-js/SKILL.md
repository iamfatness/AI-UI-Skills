---
name: babylon-js
description: "Build Babylon.js web scenes and games. Use for engine setup, camera controls, glTF, animation groups, materials, particles, and WebGL or WebGPU issues."
---

# Babylon.js

1. Identify the engine backend and installed module layout. Keep `@babylonjs` package versions compatible and include the loader registration required by the project's glTF import API.
2. Create scene, camera, and lights with the existing app conventions. For WebGPU follow the installed engine's asynchronous initialization path. Use one engine render loop and resize with the host canvas.
3. After asynchronous loading, inspect results before selecting meshes or animation groups. Remove owned observers and dispose scenes, the render loop, and the engine as ownership requires.
4. Verify camera controls, animation playback, asset paths, and repeated teardown in the target browser and backend.

## References

- [Upstream repository](https://github.com/BabylonJS/Babylon.js)
- [Project documentation](https://doc.babylonjs.com/)
