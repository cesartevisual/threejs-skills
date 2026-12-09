---
name: threejs-shaders
description: "Write and debug Three.js GLSL shaders, custom material effects, uniforms, and shader deformation."
---

# Custom Shaders

Identify the renderer and installed revision before picking a material extension. GLSL `ShaderMaterial`, `RawShaderMaterial`, and `onBeforeCompile` require WebGLRenderer. WebGPURenderer ignores `onBeforeCompile` and uses node materials, including with its WebGL2 backend. Use threejs-webgpu for the TSL port.

Debug incrementally from constant output through coordinates, texture sampling, and the effect. Read full compile/link diagnostics. Track the space of positions, normals, and light vectors. Transform normals for nonuniform scale, guard zero-length normalization and near-zero division, and check smoothstep ranges and derivative support.

Update uniform values on stable materials. Limit per-fragment work and program variants. For `onBeforeCompile` or chunk edits, verify against installed source, distinguish compile variants with the custom program cache key where needed, and keep a reproducible fixture for upgrades.

In r180, `USE_LOGDEPTHBUF` became `USE_LOGARITHMIC_DEPTH_BUFFER` and `USE_REVERSEDEPTHBUF` became `USE_REVERSED_DEPTH_BUFFER`. In r185, `inverseTransformDirection()` was deprecated. Use `transformNormalByInverseViewMatrix()` for normals and `transformDirectionByInverseViewMatrix()` for directions where exported in the installed shader chunks. [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide)

For vertex displacement, verify shading normals, conservative culling bounds, and matching depth/distance materials when casting shadows. CPU picking needs matching geometry or another intersection method. Test extreme values, resizing, mobile precision, transparent overlap, and the output color/tone-mapping boundary. Provide a standard material fallback when the effect is optional.

Check [ShaderMaterial](https://threejs.org/docs/pages/ShaderMaterial.html.md) against the installed revision.
