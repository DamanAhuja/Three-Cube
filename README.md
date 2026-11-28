# Three Cube

A spinning three.js cube you can turn with your finger (OrbitControls). One `index.html`, no package.json.

- **On desktop:** open `index.html` through any local server (modules don't load from `file://`).

**Tests in Olive:** **bare imports with nothing to install**: `import * as THREE from 'three'` and
`three/addons/...`. Because the page uses modules, the app sends it to the runner, which adds an import map
pointing `three` at a CDN. The page title shows the pixel ratio: on a phone it should read `dpr 2`, not 3.
