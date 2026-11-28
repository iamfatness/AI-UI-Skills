---
name: gifenc
description: "Encode animated GIF files with gifenc in Node.js or the browser. Use for RGBA frame indexing, palettes, transparency, timing, and binary output."
---

# gifenc

1. Read each frame as packed RGBA bytes and assert the byte count is `width * height * 4`. Generate a palette with `quantize` and pass the original RGBA data and palette to `applyPalette`.
2. Create one `GIFEncoder()`. Pass indexed pixels to `writeFrame` with the relevant palette, delay, and transparency settings. Coordinate palette generation and mapping formats, and use a shared palette when color stability across frames matters.
3. Call `finish()` once after the last frame and deliver `bytes()` as binary. Convert to a GIF Blob for browser downloads or write bytes directly in Node.
4. Decode the output with a GIF-aware viewer or parser. Check dimensions, frame count, timing, loop behavior, and transparent pixels against expected output.

## References

- [Upstream repository](https://github.com/mattdesl/gifenc)
- [Project documentation](https://github.com/mattdesl/gifenc#api)
