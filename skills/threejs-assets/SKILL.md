---
name: threejs-assets
description: "Load, validate, compress, cache, and release glTF models, textures, HDR environments, decoder assets, and user-supplied 3D files, including Blender-to-GLB handoffs and glTF-Transform optimization."
---

# Asset Loading and Optimization

Check the installed Three.js revision and inspect source format, units, dimensions, names, clips, textures, provenance and transfer size. Preserve source files and application identifiers. glTF uses meters. Check Blender's unit scale and applied transforms before export. See the [Blender scale discussion](https://discourse.threejs.org/t/scale-in-blender-and-three-js/93445).

- **Blender handoff.** When authoring or re-exporting a Blender asset for the web, use the [Blender-to-Three.js checklist](references/blender-handoff.md) to preserve pivots, node names, animation clips and material intent. Verify the raw GLB in the target loader before optimizing.
- **Loading failures.** Match decoders to installed libraries and check responses under the deployed base path. Check `response.ok` on manual fetches. Pass `onError` to `load()` or catch `loadAsync()` failures. Revoke object URLs in `finally` after loading settles.
- **Switching assets.** Expose loading, ready, failure and retry. Label `LoadingManager` progress as completed items. Show byte progress from a known transfer total or use an indeterminate indicator. Guard stale completions with a generation token or supported cancellation. Release orphaned results and keep the latest selection visible.
- **Ownership.** Cache immutable source assets. Clone scenes for independent state and use skeleton-aware cloning for skinned models. Separate eviction from unmount. Keep shared textures alive until their last consumer releases them. Release owned derivatives on eviction after their last consumer. For uploads, enforce size, complexity and external URI policy and handle malformed files.
- **Optimization.** Budget decoded GPU memory alongside transfer bytes. Compare resizing, simplification and codecs for decode time and fidelity. Verify clips, skins, morphs and metadata after conversion. See the [pipeline reference](references/pipeline.md).

## Loader revisions

- **r176.** `GLTFLoader` removed WebP and AVIF support detection. Test the encoded textures in target browsers.
- **r179.** `USDZLoader` was deprecated in favor of `USDLoader`.
- **r180.** `RGBELoader` became `HDRLoader`. With `RGBMLoader` removed, convert RGBM assets and use `EXRLoader`, `HDRLoader` or `UltraHDRLoader` for the resulting format.
- **r181.** `KTX2Loader.detectSupportAsync()` was deprecated. With WebGPURenderer, await `renderer.init()` before calling `detectSupport(renderer)`.
- **r184.** `FBXLoader` converts Z-up to Y-up. Remove redundant rotations. `FileLoader.load()` and `ImageBitmapLoader.load()` stopped returning values. Use callbacks.
- **r185.** `DRACOLoader.setDecoderConfig()` was deprecated. Convert any `PLYLoader` attributes backed by `Float64Array` to `Float32BufferAttribute` before rendering.

Exercise failures and repeated swaps and check memory across cycles. Check the [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) and [GLTFLoader API](https://threejs.org/docs/pages/GLTFLoader.html.md) against the installed revision.
