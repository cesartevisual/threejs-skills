# Symptom tree

| Symptom | First evidence | Focused next step |
| --- | --- | --- |
| Empty canvas | Console, element rect, render counter | Verify context and nonzero size; render an unlit subject |
| Model invisible | Bounds, camera, visibility/layers | Frame inspected bounds; check finite transforms |
| Import/export not found | Failing specifier, installed revision, package `exports`, target file and named export | Resolve with the app's build configuration before editing logic. [r187 export map](https://github.com/mrdoob/three.js/blob/r187/package.json), [r187 addons](https://github.com/mrdoob/three.js/tree/r187/examples/jsm), [Drei ContactShadows](https://drei.docs.pmnd.rs/staging/contact-shadows) |
| Deprecation warning after an upgrade | Installed revision, warning text and first application or dependency frame | Trace the caller and check the matching revision with threejs-upgrade. [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) |
| WebGPU pipeline creation failed | First WGSL or pipeline error, active backend, device and minimal material | Reduce the material and lighting while preserving the failure. Check device limits when the error cites a resource limit. [Three.js #34672](https://github.com/mrdoob/three.js/issues/34672) |
| WebGPU differs from WebGL | Matching camera, assets, lights and viewport with backend confirmed | Isolate shadows, environment lighting and alpha compositing. Check the change to premultiplied alpha in r185. [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) |
| First frame freezes | Cold-frame profile with decoding, uploads and pipeline compilation timed separately | If compilation dominates, use threejs-performance to evaluate `compileAsync()` support and measure precompilation. [r187 renderer source](https://github.com/mrdoob/three.js/blob/r187/src/renderers/common/Renderer.js) |
| Environment black or magenta on one GPU | Same asset and revision on affected and comparison devices, with actual backend recorded | Reproduce on the affected device before editing. Compare direct lighting with PMREM-based lighting. For device-specific shadow crashes, isolate shadows in the reproduction. [Mali-G76 since r187](https://github.com/mrdoob/three.js/issues/35700), [Android shadows](https://github.com/mrdoob/three.js/issues/33048) |
| Model black | Unlit comparison, environment, normals | Separate lighting/reflection from texture/topology |
| Washed-out colors | Texture tags and output stages | Trace duplicate conversion and tone mapping |
| Parse exception | Actual HTTP response | Check HTML route fallback, CORS, decoders |
| Surface flicker | Camera planes, duplicate surfaces | Separate precision, overlap and transparency |
| Shadow stripes/detachment | Shadow frustum and scale | Tighten coverage and tune bias incrementally |
| Picking offset | View rectangle and pointer | Reproduce after scrolling; fix coordinates |
| Drag snaps under parent | Parent matrix and drag space | Convert world result to local parent space |
| Stale model appears | Request ordering | Guard completion and release superseded loads |
| Scene duplicates on navigation | Mount, loop, listener counts | Repair teardown and development remount assumptions |
| Demand scene freezes | Invalidation and motion owners | Invalidate mutations and ongoing damping |
| Context/device loss | Browser error and memory trend | Provide recovery and inspect resource pressure |

Check backend flags in the installed source after renderer initialization. The r187 implementation exposes `renderer.backend.isWebGPUBackend` and `renderer.backend.isWebGLBackend` on `WebGPURenderer`. Its Inspector addon can help inspect the frame. [WebGPU backend](https://github.com/mrdoob/three.js/blob/r187/src/renderers/webgpu/WebGPUBackend.js), [WebGL fallback](https://github.com/mrdoob/three.js/blob/r187/src/renderers/webgl-fallback/WebGLBackend.js), [Inspector addon](https://github.com/mrdoob/three.js/blob/r187/examples/jsm/inspector/Inspector.js)

Since r185, uncaptured WebGPU errors reach the renderer's error handler. Start with the first WGSL or pipeline error in the console. [r185 WebGPU backend](https://github.com/mrdoob/three.js/blob/r185/src/renderers/webgpu/WebGPUBackend.js)

Preserve the minimal reproduction and original failing action. Remove diagnostic helpers/materials after fixing the cause. If browser access is unavailable, give precise reproduction steps and mark pixel verification as not run.
