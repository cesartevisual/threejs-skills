# WebGPU and TSL migration

Start with the installed `three` version, its package exports, and the matching tagged source or examples. Keep that version pinned during a port. Use the [Three.js Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) to cross revision boundaries and check current [TSL documentation](https://threejs.org/docs/pages/TSL.html.md) against the installed APIs.

## Imports and initialization

| Situation | What to use |
| --- | --- |
| Bundled WebGPU scene | Import Three.js classes from `three/webgpu` and node functions from `three/tsl`. Keep imports and addons on one Three.js instance. Avoid mixing classes from `three` and `three/webgpu`. |
| Browser import map | Map both `three` and `three/webgpu` to `build/three.webgpu.js`, and `three/tsl` to `build/three.tsl.js`. Use the same installed revision for all URLs, including addons. |
| Frame loop since r181 | `renderer.setAnimationLoop()` initializes the renderer before the callback runs. Call synchronous `render()` and `compute()` once initialized. |
| On-demand or earlier setup since r181 | `await renderer.init()` before rendering, computing, calling `renderer.hasFeature()`, or calling `ktx2Loader.detectSupport(renderer)`. Use the loop's automatic initialization only for work inside its callback. |
| Older async calls | r181 deprecated `renderAsync()`, `computeAsync()`, `clearAsync()`, `initTextureAsync()`, `hasFeatureAsync()`, and `KTX2Loader.detectSupportAsync()`. Initialize first and use their synchronous counterparts. r181 removed `waitForGPU()`. |
| First visible frame | Set `scene.environment` and the materials first. On revisions with `compileAsync`, await `renderer.compileAsync(scene, camera)` before revealing the scene. Configure and warm the actual postprocessing path too, then measure the first visible frame. |
| WebGL2 fallback | Where supported (verified in r181), construct `WebGPURenderer` with `forceWebGL: true` to exercise its WebGL2 backend. Keep the node materials and pipeline and verify feature support separately. |

[Tagged r187 import map example](https://github.com/mrdoob/three.js/blob/r187/examples/webgpu_compute_particles.html) · [Renderer API](https://threejs.org/docs/pages/Renderer.html.md) · [KTX2Loader API](https://threejs.org/docs/pages/KTX2Loader.html.md)

## Port GLSL to TSL

| GLSL or WebGL pattern | WebGPURenderer approach |
| --- | --- |
| `uniforms.x.value` | Create `const x = uniform(initialValue)` once and update `x.value`. |
| Varying | Use `varying()` for a named interpolated value or `vertexStage()` to evaluate a node in the vertex stage. |
| `onBeforeCompile` or chunk patch | Move the effect into the appropriate node material slot, such as `colorNode`, `positionNode`, `normalNode`, `emissiveNode`, `opacityNode`, or `outputNode`. Check the concrete material for available slots and their expected types. |
| `#define` | Choose static variants in JavaScript when building the graph. Use TSL `If` for shader control flow or `select` for a conditional value. |
| `vMapUv` | Sample with `texture(map, uv())` for explicit geometry UVs. Preserve the old UV channel and map transform. For the texture's default UV and transform handling, use `texture(map)`. |
| GLSL helper function | Wrap reusable node expressions and control flow in `Fn()`. |
| Vertex deformation | `positionNode` replaces the local position. To keep skinning or morphing, build on the deformed value, such as `positionLocal.add(offset)`. `positionGeometry` is the raw attribute, so a node built from it discards that deformation. Check the deformed mesh at extreme poses. |
| `RawShaderMaterial` | There is no general equivalent. Port to TSL, embed a backend-specific function via `wgslFn` or `glslFn` if exported by the installed revision, or keep WebGLRenderer. Test each backend promised by a native code node. |

[NodeMaterial API](https://threejs.org/docs/pages/NodeMaterial.html.md) · [MeshStandardNodeMaterial API](https://threejs.org/docs/pages/MeshStandardNodeMaterial.html.md) · [Raw shader discussion](https://github.com/mrdoob/three.js/issues/29781)

## TSL revision boundaries

| Revision | Change to check |
| --- | --- |
| r179 | Replace `label()` with `setName()`. |
| r181 | Replace `PI2` with `TWO_PI`. |
| r185 | Replace `directionToColor()` with `packNormalToRGB()` and `colorToDirection()` with `unpackRGBToNormal()`. |
| r187 | Struct storage is always indexed, even for a single struct. Use `bufferNode.element(0).get('member')` in place of `bufferNode.get('member')`. |
| r187 | TSL math operands and parameters can widen implicitly to a common type. Check casts and expected scalar or vector types when sharing code across the boundary. |

## Compute and composer ports

| Task | Approach |
| --- | --- |
| GPU compute | Use `instancedArray()` for an instanced storage allocation or `storage()` to wrap an appropriate attribute. Create a dispatch with `Fn(...)().compute(count)` and call `renderer.compute(dispatch)` after initialization. Verify storage layout, count, and bounds. |
| Readback | Reuse GPU data directly when possible. Budget and measure necessary `getArrayBufferAsync()` calls on the storage attribute. Verify support on each target backend. |
| Composer replacement | Use `RenderPipeline` from r183 (`PostProcessing` on earlier revisions that provide it) with TSL `pass(scene, camera)`. Compose effect nodes into the pipeline's `outputNode` and let the pipeline render the final frame. The WebGL2 backend of WebGPURenderer still uses the node pipeline. |
| Depth effect | Reuse the color scene pass's depth. Verify `scenePass.getTextureNode('depth')` for raw depth, `getViewZNode()` for view-space Z, or `getLinearDepthNode()` for normalized linear depth on the installed `PassNode`. Match the input to the effect. |

[RenderPipeline API](https://threejs.org/docs/pages/RenderPipeline.html.md) · [PassNode API](https://threejs.org/docs/pages/PassNode.html.md) · [Tagged r181 depth-of-field example](https://github.com/mrdoob/three.js/blob/r181/examples/webgpu_postprocessing_dof.html) · [Depth reuse discussion](https://github.com/mrdoob/three.js/issues/33062)
