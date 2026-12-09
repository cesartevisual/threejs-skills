---
name: threejs-lighting
description: "Light Three.js scenes using environment maps, direct lights, baked light, cascaded sun shadows, and tuned shadow maps, including shadow changes after upgrades."
---

# Lighting and Shadows

Check the installed Three.js revision, renderer and backend first.

- **Dark or flat PBR.** Test a mapped environment with a controlled key light. If metallic glTF turns black with CSM, check environment reflections and CSM shader compatibility. Choose background and illumination independently. Dispose replaced environments and owned intermediates after shared consumers finish.
- **Shadow defects.** Inspect the frustum with a helper and tighten coverage before raising resolution. Tune bias and normal bias at scene scale. Check acne, detached contacts, thin surfaces and moving subjects at the frustum edge. Limit casters and receivers. For static scenes, try demand-driven updates and measure shadow cost on the target device.
- **Shadows changed after an upgrade or renderer switch.** Compare the same scene on each backend. Use soft `PCFShadowMap` where `PCFSoftShadowMap` was deprecated on WebGLRenderer (r182) or removed from WebGPURenderer (r186). Reduce or remove old WebGPURenderer acne bias from r183. Test point-light cube-face seams, fixed in r187.
- **Large outdoor scenes.** Use cascaded `SunLight` (r186, `three/addons/lights/SunLight.js`). Small, bounded scenes get better coverage from a fitted directional shadow. On WebGPURenderer, use `renderer.library.addLight(SunLightNode, SunLight)` in r186 or `SunLight.registerNode(SunLightNode)` from r187. For many point or spot lights, try `ClusteredLighting` on `renderer.lighting` (r185).
- **Environments.** Use `HDRLoader` from r180. Recheck background and environment rotation from r184. Compare reflections to a same-revision reference after `RoomEnvironment` changes in r183 and PMREM changes in r186 and r187. On WebGPURenderer, use `CubeRenderTarget` in place of `WebGLCubeRenderTarget` from r183.
- **Architectural lighting.** Before adding lights, try baked lightmaps on a second UV set, ambient occlusion and baked probes. Check the installed addon: r186 renamed the WebGL `LightProbeGrid` to `LightProbeGridWebGL`, freeing `LightProbeGrid` for WebGPU.

[Light API](https://threejs.org/docs/pages/Light.html.md) · [SunLight](https://threejs.org/docs/pages/SunLight.html.md) · [ClusteredLighting](https://threejs.org/docs/pages/ClusteredLighting.html.md) · [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) · [r186 notes](https://github.com/mrdoob/three.js/releases/tag/r186) · [r187 notes](https://github.com/mrdoob/three.js/releases/tag/r187)
