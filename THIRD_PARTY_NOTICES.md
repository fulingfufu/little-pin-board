# Third-party notices

## opencode-rune — MIT

This page is a JavaScript port of the pin board from **OpenCode (Rune)**:

- Repository: <https://github.com/anomalyco/opencode-rune>
- Ported sources: `features/egg/src/pins/{mod,machine,physics,draw}.rs`,
  `features/egg/src/pins.wgsl`, `features/egg/src/sound/web.rs`,
  `features/egg/src/sound/mod.rs`, `features/egg/src/rng.rs`
- License: MIT

```
MIT License

Copyright (c) 2026 Anomaly

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Fonts, images, audio

- **No audio assets.** Every sound is synthesised at runtime by the ported
  Web Audio graph (filtered noise through a convolver and a limiter). Nothing
  is loaded from disk or the network.
- **No image assets.** The wordmark is generated from a 78×14 character grid;
  the rest is drawn from quads.
- **No custom fonts.** The UI uses the system font stack.

## Browser APIs used

Canvas 2D, Pointer Events, Web Audio API, `FileReader`/`createObjectURL`
(local only), `prefers-reduced-motion`. No third-party libraries, no CDN.
