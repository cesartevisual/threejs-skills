---
name: threejs-performance
description: "Profile and optimize Three.js frame time, shader compile stalls, draw calls, GPU workload, asset memory, and resource leaks."
---

# Performance and Memory

Run the same interaction on a representative device before and after editing. Record scene state, viewport, pixel ratio, backend, asset sizes, and frame-time distribution. Measure cold load, decode, and compilation separately from warmed frames. Use the [profiling worksheet](references/profile.md) for mixed bottlenecks or repeated measurement runs.

Check the installed revision and backend. Time `compileAsync` separately, then await it before revealing the scene. On WebGPURenderer it became non-blocking in r184 and compiles pipelines in parallel since r187. [r184](https://github.com/mrdoob/three.js/releases/tag/r184) · [r187](https://github.com/mrdoob/three.js/releases/tag/r187)

For CPU overhead with many meshes, compare the same scene on WebGPU and the WebGL2 backend. Reduce object count and material variants with BatchedMesh, instancing or merging. With many lights, measure shader variants and try fewer shadow casters or WebGPU `ClusteredLighting` since r185. Share one renderer across views. On mobile, budget DPR, shadow-map size and effect resolution. [r185](https://github.com/mrdoob/three.js/releases/tag/r185)

Logarithmic depth can cost fill rate. Prefer reversed depth where supported. WebGLRenderer uses `reversedDepthBuffer` since r179, and reversed depth takes precedence over logarithmic depth when active since r187. [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) · [r187 renderer](https://github.com/mrdoob/three.js/blob/r187/src/renderers/common/Renderer.js)

Isolate one variable at a time. Lower resolution to probe fill cost. Toggle shadows, effects and animation individually. Measure upload and readback costs. Reuse frame data and avoid recompilation in the loop.

Track ownership of geometries, materials, textures, targets, controls, mixers, observers, and listeners. Dispose owned resources when their last consumer releases them. Since r186, `Object3D.dispose()` releases object-specific GPU data. Dispose shared geometry, materials and textures explicitly after final release. Await WebGPURenderer disposal since r186. Keep explicit disposal with the internal `WeakRef` and `FinalizationRegistry` introduced in r187. [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) · [r186 renderer](https://github.com/mrdoob/three.js/blob/r186/src/renderers/common/Renderer.js) Repeat mounts and asset swaps after warmup. Look for unexplained growth across runs because internal caches can keep counters above zero. Heap and renderer.info provide partial evidence about memory.

Check that the result preserves required appearance and interaction. Report device, method, before/after values, and measurement limits. For WebGPU frame timing since r181, assign an `Inspector` from `three/addons/inspector/Inspector.js` to `renderer.inspector`. Report unavailable GPU timings. [r181 Inspector](https://github.com/mrdoob/three.js/blob/r181/examples/jsm/inspector/Inspector.js) · [WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html.md)
