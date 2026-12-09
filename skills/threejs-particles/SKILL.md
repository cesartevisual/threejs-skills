---
name: threejs-particles
description: "Build Three.js particle systems, point clouds, Gaussian splats, large repeated datasets, and CPU or GPU simulations."
---

# Particles and Large Data

Set a count, lifetime, spawn rate, interaction, and device target. Use Points for simple sprites, instanced quads when device point-size limits or appearance require them, and GPU simulation when the workload warrants it. Compare frame time at different render resolutions or sprite sizes to detect transparent overdraw. Choose a sorting or transparency approximation deliberately.

Reuse fixed-capacity buffers and typed-array slots. Track particle IDs independently of slot indices. When a slot is recycled, assign a new ID and invalidate selections of the retired particle. Seed randomness for reproducible checks. Allow for GPU deformation in culling bounds and interaction.

For WebGPU particle simulation, use TSL compute and consult threejs-webgpu. For GPU simulation, define initial state, ping-pong resources, precision, and backend support. Reset state and presentation time together. Limit readbacks and use CPU proxies or deliberate sampling for interaction. For point clouds, stream and cull spatial chunks with detail tied to projected size. Preserve source units and coordinate origins.

Match the installed Three.js revision before choosing a splat implementation. Since r186, `GaussianSplat` from `three/addons/objects/GaussianSplat.js` requires WebGPURenderer and supports its `forceWebGL` backend. Use `GaussianSplatPLYLoader` for splat PLY files and verify the exports because names changed during r186. `autoSort` sorts each object independently. Test overlapping splat objects, since global sorting is still open. Budget overdraw and DPR. On WebGLRenderer, use a compatible installed library such as Spark or ask before switching renderers. [r186](https://github.com/mrdoob/three.js/releases/tag/r186) · [GaussianSplat](https://threejs.org/docs/pages/GaussianSplat.html.md) · [PLY loader](https://threejs.org/docs/pages/GaussianSplatPLYLoader.html.md) · [Global sorting](https://github.com/mrdoob/three.js/issues/34256)

Check max count and lifetime, resize, reproducible reset, sustained memory, mobile fill rate, and any promised fallback without compute. Check [Points](https://threejs.org/docs/pages/Points.html.md) and backend APIs against the installed revision.
