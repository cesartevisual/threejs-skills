# Three.js Revision Checklist

Verify against the installed and target packages. Each row gives the first revision affected. Read all intervening sections and follow their linked implementation changes for details. Use the Migration Guide for revisions before r176 and for changes outside this checklist. [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) · [r185 release](https://github.com/mrdoob/three.js/releases/tag/r185) · [r186 release](https://github.com/mrdoob/three.js/releases/tag/r186) · [r187 release](https://github.com/mrdoob/three.js/releases/tag/r187)

## Loaders and assets

| Revision | Change | Action |
| --- | --- | --- |
| r176 | `GLTFLoader` drops WebP and AVIF support detection. | Check the browsers that must decode these textures. Supply compatible assets when required. |
| r179 | `USDZLoader` is deprecated. | Use `USDLoader` on the target revision and check representative USD assets. |
| r180 | `RGBELoader` is renamed to `HDRLoader`. | Update the addon import and constructor together. |
| r180 | `RGBMLoader` is removed. | Convert RGBM assets to a supported HDR format and select the matching loader, such as `EXRLoader` for EXR. |
| r181 | `KTX2Loader.detectSupportAsync()` is deprecated. | Initialize `WebGPURenderer` first, then call `detectSupport(renderer)` before loading. |
| r184 | `FBXLoader` converts +Z-up models to +Y-up. | Remove redundant application rotations after checking the affected assets. |
| r184 | `FileLoader.load()` and `ImageBitmapLoader.load()` stop returning the result. | Read the result in `onLoad` or await `loadAsync()`. |
| r185 | `DRACOLoader.setDecoderConfig()` is deprecated as decoding moves toward WASM. | Check WASM delivery and remove legacy decoder overrides when the target allows it. |
| r185 | `DRACOLoader` and `KTX2Loader` default to module-relative decoder URLs. | Verify decoder requests in the production build. For explicit hosting, use `setDecoderPath()` or `setTranscoderPath()` on the respective loader. [Draco source](https://github.com/mrdoob/three.js/blob/r185/examples/jsm/loaders/DRACOLoader.js) · [KTX2 source](https://github.com/mrdoob/three.js/blob/r185/examples/jsm/loaders/KTX2Loader.js) |
| r185 | `PLYLoader` preserves declared field types, including `Float64Array`. | Convert attributes that need GPU rendering to `Float32BufferAttribute`. |
| r186 | Texture `Source` is renamed to `TextureSource`. | Update direct references and imports from the target package. |

## Renderer and WebGPU

| Revision | Change | Action |
| --- | --- | --- |
| r178 | `MultiplyBlending` and `SubtractiveBlending` require `Material.premultipliedAlpha`. | Enable premultiplied alpha on those materials and check compositing. |
| r179 | The `WebGLRenderer` option `reverseDepthBuffer` becomes `reversedDepthBuffer`. | Update the option and verify depth-dependent rendering. |
| r180 | WebGL renames `USE_REVERSEDEPTHBUF` and `USE_LOGDEPTHBUF`. | Use `USE_REVERSED_DEPTH_BUFFER` and `USE_LOGARITHMIC_DEPTH_BUFFER` in affected shader code. |
| r181 | WebGPU methods such as `renderAsync()`, `computeAsync()` and `clearAsync()` are deprecated. | Await `renderer.init()` before calling synchronous methods outside a renderer-managed animation loop. |
| r181 | WebGPU removes `waitForGPU()`. | Remove the obsolete call and verify completion or readback using the API for that operation on the target revision. |
| r182 | WebGPU renames the `colorBufferType` option and `getColorBufferType()` getter. | Use `outputBufferType` and `getOutputBufferType()`. |
| r183 | WebGPU stops accepting `WebGLCubeRenderTarget`. | Use `CubeRenderTarget` in the WebGPU path. |
| r185 | WebGPU changes premultiplied-alpha handling. | Compare canvas compositing. Use an opaque scene background or clear color when HTML blending is unnecessary. |
| r187 | WebGL stops scaling `setViewport()` and `setScissor()` by pixel ratio while a render target is bound. | Pass target-pixel dimensions for offscreen work and test at a device pixel ratio above one. |
| r187 | Three.js removes code deprecated in r177. | Search project imports and dependency call sites for the removed APIs. Check the release notes and target exports. |

## TSL

| Revision | Change | Action |
| --- | --- | --- |
| r179 | TSL renames `label()` to `setName()`. | Update node-naming calls. |
| r181 | TSL renames `PI2` to `TWO_PI`. | Update the import and references. |
| r185 | `positionLocal` in `material.positionNode` no longer updates internal vertex transforms. | `positionNode` overwrites the local position. Build on `positionLocal` (for example `positionLocal.add(offset)`) to keep skinning or morphing; `positionGeometry` is the raw attribute and drops it. |
| r185 | `directionToColor()` becomes `packNormalToRGB()`. | Update the normal packing call and import. |
| r185 | `colorToDirection()` becomes `unpackRGBToNormal()`. | Update the normal unpacking call and import. |
| r185 | WebGL shader chunks deprecate `inverseTransformDirection()`. | Use `transformNormalByInverseViewMatrix()` for normals and `transformDirectionByInverseViewMatrix()` for directions. |
| r187 | Struct storage is treated as an array even for one element. | Use `storage.element(0).get('member')` for single-struct access. |
| r187 | Math operands and parameters can widen to a common type implicitly. | Recheck scalar and vector types where shader behavior changes. |

## Postprocessing

| Revision | Change | Action |
| --- | --- | --- |
| r179 | `TRAAPassNode` becomes `TRAANode` and changes setup. | Use the target TRAA example to update pass inputs and test moving objects. [TRAANode API](https://threejs.org/docs/pages/TRAANode.html.md) |
| r180 | `DepthOfFieldNode` has a new API. | Rebuild the node setup against the target example and verify focus distance and blur. [DepthOfFieldNode API](https://threejs.org/docs/pages/DepthOfFieldNode.html.md) |
| r180 | `ReflectorNode`, `AnamorphicNode` and `GaussianBlurNode` rename vector `resolution` to scalar `resolutionScale`. | Convert settings to a scalar and check output size and appearance. |
| r181 | `GTAONode` stores AO only in the red channel. | Multiply scene RGB by the AO sample's `.r` and preserve scene alpha. |
| r181 | `PassNode` renames `setResolution()` and `getResolution()`. | Use `setResolutionScale()` and `getResolutionScale()`. |
| r183 | WebGPU `PostProcessing` becomes `RenderPipeline`. | Update the WebGPU import and constructor. Keep a working WebGL `EffectComposer` for a WebGL upgrade. [RenderPipeline API](https://threejs.org/docs/pages/RenderPipeline.html.md) |
| r185 | `AnamorphicNode` is removed. | Adapt the effect to `BloomNode` and retune the appearance. |
| r185 | `GTAONode` yields darker, broader occlusion. | Compare matched views and retune `radius` or `scale` if needed. |
| r186 | `GTAONode` changes its distance model. | Remove now-ineffective `distanceExponent` and `distanceFallOff` settings and recheck occlusion. |
| r187 | `pixelationPass()` takes a number for `pixelSize`. | Pass a numeric value in place of a node. |

## Lighting and color

| Revision | Change | Action |
| --- | --- | --- |
| r177 | `ColorManagement.fromWorkingColorSpace()` becomes `workingToColorSpace()`. | Update the conversion out of working space. |
| r177 | `ColorManagement.toWorkingColorSpace()` becomes `colorSpaceToWorking()`. | Update the conversion into working space. |
| r181 | PBR changes indirect specular and improves energy conservation, especially on rough surfaces. | Compare matched reference renders before retuning materials. |
| r181 | PMREM improves reflections. | Include reflective surfaces in reference renders. |
| r182 | `PCFSoftShadowMap` is deprecated in WebGL. | Switch to `PCFShadowMap` on the affected revision and retune softness. |
| r183 | WebGPU shadow bias behavior changes. | Recheck acne and contact shadows. Reduce old bias compensation where needed. |
| r183 | `RoomEnvironment` changes its scene position. | Regenerate derived environments and compare lighting before accepting a new baseline. |
| r183 | `Sky` and `SkyMesh` drop legacy gamma correction. | Re-baseline the sky and verify the output color pipeline. |
| r184 | Environment and background rotations align with object rotations. | Remove old compensating rotations where applicable and compare orientation. |
| r185 | `TiledLighting` is removed. | Evaluate `ClusteredLighting` on `renderer.lighting` for WebGPU scenes with many local lights. [ClusteredLighting API](https://threejs.org/docs/pages/ClusteredLighting.html.md) |
| r186 | PBR energy conservation changes again. | Compare diffuse, sheen and specular response under matched lighting. |
| r186 | WebGPU removes support for `PCFSoftShadowMap`. | Use `PCFShadowMap` and verify the WebGPU result separately. |
| r186 | WebGL warns that `PCFSoftShadowMap` has been removed and falls back to `PCFShadowMap`. | Replace old settings even if the constant still imports. [r186 WebGL shadow source](https://github.com/mrdoob/three.js/blob/r186/src/renderers/webgl/WebGLShadowMap.js) |
| r186 | `LightProbeGrid` and its helper become `LightProbeGridWebGL` and `LightProbeGridHelperWebGL`. | Update WebGL imports and verify local irradiance. |
| r186 | `SunLight` adds cascaded shadows. | Evaluate it for large scenes. Use the light registration API for the installed WebGPU revision. [SunLight API](https://threejs.org/docs/pages/SunLight.html.md) |
| r187 | PMREM uses cube render targets and drops `CubeUVReflectionMapping`. | Update code relying on the old layout or mapping and compare reflections. |
| r187 | WebGPU moves light node registration from `renderer.library.addLight()` to the light class. | Call `CustomLight.registerNode(CustomLightNode)` with the project's light and node classes. |
| r187 | `MeshPhysicalMaterial.iridescenceThicknessRange` is deprecated. | Set `iridescenceThicknessMinimum` and `iridescenceThicknessMaximum` separately. |

## Geometry and objects

| Revision | Change | Action |
| --- | --- | --- |
| r176 | `CapsuleGeometry` renames `length` to `height`. | Update parameter references and check capsule dimensions. |
| r179 | `Timer` moves into core. | Use the core export where supported. For code spanning the change, feature-detect and adapt timing calls to the available class. [Timer API](https://threejs.org/docs/pages/Timer.html.md) |
| r183 | `Clock` is deprecated. | Use `Timer` and call `update()` before reading the delta. In browser loops, connect it to `document` to handle tab visibility and dispose it on teardown. [Timer API](https://threejs.org/docs/pages/Timer.html.md) |
| r184 | `FirstPersonControls` changes its interaction model and mobile support. | Retest pointer and touch behavior against the installed implementation. |
| r185 | `Object3D.updateWorldMatrix()` respects `matrixWorldNeedsUpdate`. | Set the flag after manual writes to `matrix` when `matrixAutoUpdate` is off. |
| r186 | `Object3D` gains `dispose()`. | Call `super.dispose()` from custom overrides on the affected revision and track ownership of shared resources separately. |
| r186 | `SimplifyModifier.modify()` becomes async and uses meshoptimizer. | Await it and inspect the resulting mesh. |
| r186 | `BufferGeometryUtils.toTrianglesDrawMode()` updates the index in place. | Clone the geometry first if another consumer needs the original. |
| r186 | The `GaussianSplat` addon is added. | Check for `WebGPURenderer`, including its WebGL2 backend, before using it. Preserve the current renderer unless a migration is authorized. [GaussianSplat API](https://threejs.org/docs/pages/GaussianSplat.html.md) |

## XR

| Revision | Change | Action |
| --- | --- | --- |
| r187 | The XR camera takes its transform and projection from the first sub-camera. | Recheck stereo-dependent camera math and avoid assuming the parent represents a centered eye pose. |

## React Three Fiber

For a requested Fiber 9 → 10 migration, check the installed peer ranges and choose the renderer entry deliberately. The Fiber 10 beta default uses `WebGPURenderer`, including when it falls back to its WebGL2 backend. Use `@react-three/fiber/legacy` when the app still needs WebGLRenderer GLSL materials or WebGL-only postprocessing. See threejs-r3f for the migration workflow. [Fiber v10 migration guide](https://github.com/pmndrs/react-three-fiber/blob/v10/docs/migration/v10.mdx)
