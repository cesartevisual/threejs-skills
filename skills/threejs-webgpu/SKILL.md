---
name: threejs-webgpu
description: "Build or migrate Three.js WebGPURenderer, TSL node materials, GLSL-to-TSL ports, GPU compute, and WebGPU parity or first-frame issues."
---

# WebGPU and TSL

Check the installed Three.js revision, exports, and feature support first. Keep WebGLRenderer unless the project needs TSL, node materials, compute, or RenderPipeline, or the user requests WebGPU. Use consistent imports. Library code supporting both renderer classes can branch on `renderer.isWebGPURenderer`. Inspect the active backend separately.

Since r181, synchronous `render()` and `compute()` require initialization. `setAnimationLoop()` initializes before its callback. Otherwise `await renderer.init()` before on-demand rendering, `hasFeature()`, or `KTX2Loader.detectSupport()`. See the [migration reference](references/migration.md) for imports, async deprecations, GLSL ports, compute, and composer replacements.

Set `scene.environment` first, then `await renderer.compileAsync(scene, camera)` before revealing the scene if the installed revision exposes it. Update uniform values in place. Map presence, `side`, and material features affect pipeline variants. Measure texture swaps because they triggered recompiles on some revisions. [First-frame stalls](https://github.com/mrdoob/three.js/issues/33685) · [Material initialization](https://github.com/mrdoob/three.js/issues/33821) · [Texture swaps](https://github.com/mrdoob/three.js/issues/34393)

Compare appearance per backend. Recheck shadow bias after r183, which reduced the bias needed. For r185 premultiplied-alpha changes, use an opaque background or clear color unless compositing over HTML. Compare environment reflections after the r187 PMREM cube-target change. [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide)

Since r185, check console WGSL diagnostics. For private-address-space pipeline errors, reduce per-material variables or lights. For many lights, check the r185 `ClusteredLighting` addon and `renderer.lighting`. [r185 diagnostics](https://github.com/mrdoob/three.js/blob/r185/src/renderers/webgpu/utils/WebGPUPipelineUtils.js) · [Pipeline limit](https://github.com/mrdoob/three.js/issues/34672) · [r185 ClusteredLighting](https://github.com/mrdoob/three.js/blob/r185/examples/jsm/lighting/ClusteredLighting.js)

For compute, check storage layout, dispatch bounds, and synchronization. Keep data on the GPU and budget readbacks. Track buffer and target ownership. Handle device loss or initialization failure with bounded recovery and an explicit fallback. Since r186, await `renderer.dispose()` before remounting or recreating during HMR. On r186, first await any pending `renderer.init()`; r187 waits for it inside `dispose()`. Verify release of renderer-owned devices and leave caller-supplied devices to their owner. [r186 release notes](https://github.com/mrdoob/three.js/releases/tag/r186) · [r186 backend disposal](https://github.com/mrdoob/three.js/blob/r186/src/renderers/webgpu/WebGPUBackend.js)

Exercise the requested device and each promised fallback with that backend selected. Record unavailable features and observed parity. `navigator.gpu` only establishes API availability. [Renderer choice](https://threejs.org/docs/llms.txt) · [WebGPURenderer API](https://threejs.org/docs/pages/WebGPURenderer.html.md)
