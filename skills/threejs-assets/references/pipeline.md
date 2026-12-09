# Asset Pipeline and Decoder Delivery

Check the installed Three.js revision and glTF-Transform CLI version before choosing formats, APIs or flags.

## Inspect and optimize glTF

1. Run `gltf-transform inspect input.glb` to identify large textures, expensive meshes and extensions already in use.
2. Choose targeted passes for the measured cost. Confirm commands and flags with the installed CLI's `--help` and subcommand help.

| Goal | Command and tradeoff |
| --- | --- |
| Optimize several parts of the asset | `optimize`. If code selects node names, extras or material variants, disable joining and flattening (`--join false --flatten false` where supported). Verify those identifiers still resolve. |
| Reduce mesh transfer size | Compare `meshopt` and `draco` for transfer bytes, decode time on target devices and fidelity. Inspect the output extension. Draco uses `KHR_draco_mesh_compression`. Meshopt assets can use `EXT_meshopt_compression` or `KHR_meshopt_compression`. `GLTFLoader` gained KHR support in r183. |
| Reduce texture dimensions | `resize` to the resolution needed at the intended display size. Budget decoded GPU memory alongside download size. |
| Compress color maps | `etc1s` for maps that tolerate artifacts. Check gradients, fine detail and alpha edges. |
| Preserve normal and data maps | `uastc` for normals and packed data maps where artifacts can change shading. Check the result on the target renderer. |

3. Inspect the result again and load it in the app. Verify clips, skins, morph targets, extras, variants and the node names the app selects.

Sources: [glTF-Transform CLI](https://gltf-transform.dev/cli), [Three.js r183 release](https://github.com/mrdoob/three.js/releases/tag/r183), [GLTFLoader API](https://threejs.org/docs/pages/GLTFLoader.html.md).

## Deliver matching decoders

| Three.js revision | Hosting |
| --- | --- |
| r185 onward | `DRACOLoader` and `KTX2Loader` default to module-relative URLs constructed with `new URL(…, import.meta.url)`. Let the bundler emit those files. For explicit hosting, configure `DRACOLoader.setDecoderPath()` with a directory or `{ js, wasm }` URLs and `KTX2Loader.setTranscoderPath()` with a directory. |
| Before r185 | Copy the matching files from the installed `three/examples/jsm/libs/draco/` and `three/examples/jsm/libs/basis/` as needed. Use the Draco glTF files for GLBs where applicable. Point the loaders to their deployed directories. |

If a Webpack or Nx build tries to resolve `fs` and `path` from the r185 Emscripten browser decoder, apply `resolve.fallback: { fs: false, path: false }` in the Webpack config. Preview under the production base path and inspect actual wrapper and WASM responses. HTML with status 200 can be the SPA fallback.

For drei `useGLTF`, check the installed signature for `extendLoader`. Use it to call `loader.setKTX2Loader(ktx2Loader)` with a shared KTX2 loader configured for the active renderer. With WebGPURenderer on r181 and later, await `renderer.init()` before `detectSupport(renderer)`. Run KTX2 preloads only after renderer support is known.

Sources: [r185 release](https://github.com/mrdoob/three.js/releases/tag/r185), [r185 DRACOLoader source](https://github.com/mrdoob/three.js/blob/r185/examples/jsm/loaders/DRACOLoader.js), [r185 KTX2Loader source](https://github.com/mrdoob/three.js/blob/r185/examples/jsm/loaders/KTX2Loader.js), [Webpack/Nx issue](https://github.com/mrdoob/three.js/issues/34627), [drei useGLTF](https://drei.docs.pmnd.rs/loaders/gltf-use-gltf), [drei KTX2 issue](https://github.com/pmndrs/drei/issues/2639).
