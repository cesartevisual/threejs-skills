---
name: threejs-deployment
description: "Prepare and verify Three.js web builds, asset hosting, decoder paths, caching, and deployment compatibility."
---

# Build and Delivery

Start with the installed Three.js revision, build tool, hosting target, base path and browser requirements. If the console warns `Multiple instances of Three.js being imported`, run `npm ls three`, then dedupe compatible dependencies or alias resolution to one copy. Keep addons on the same revision and use either CDN or package imports throughout the app. Check peer dependencies before upgrades and verify lazy-loaded helpers stay out of the initial bundle.

For no-build pages, pin every import map URL to the project's Three.js version. Map `three` to `build/three.module.js` for WebGLRenderer. For WebGPURenderer, map both `three` and `three/webgpu` to `build/three.webgpu.js` and map `three/tsl` to `build/three.tsl.js`. Map `three/addons/` to `examples/jsm/` for either renderer. See the [official import map examples](https://threejs.org/docs/llms-full.txt) and the [r186 GaussianSplat example](https://github.com/mrdoob/three.js/blob/r186/examples/webgpu_gaussian_splat.html#L31-L39).

Use build-aware URLs for models, textures, workers, WASM, and decoders. Since r185, `DRACOLoader` and `KTX2Loader` default to module-relative URLs via `new URL(…, import.meta.url)`. Check that the bundler emits them, or set build-aware paths via `setDecoderPath()` and `setTranscoderPath()` respectively. If Webpack or Nx tries to resolve Node modules from the Emscripten decoder, use `resolve.fallback: { fs: false, path: false }`. See the [r185 release](https://github.com/mrdoob/three.js/releases/tag/r185) and [Webpack/Nx issue](https://github.com/mrdoob/three.js/issues/34627).

Preview the production build under its actual nested base and reload a deep route. Inspect response status, MIME type, and body for GLBs, decoder wrappers and WASM. A fallback route can return HTML with status 200.

Set CORS for cross-origin assets and scope CSP to the worker and decoder setup. Check secure context requirements and enable cross-origin isolation only when the feature requires it. Verify affected third-party resources if isolation is enabled.

Cache hashed assets immutably and coordinate HTML, manifest, and service worker updates so new code gets matching decoders. Exercise errors, required offline behavior, and promised device fallbacks. Validate the build locally and verify any authorized deployment before reporting its URL.

For Vite, check [asset URL handling](https://vite.dev/guide/assets) against the installed version.
