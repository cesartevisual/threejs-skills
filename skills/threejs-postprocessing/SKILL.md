---
name: threejs-postprocessing
description: "Add or debug Three.js bloom, antialiasing, ambient occlusion, depth effects, and render-target composition."
---

# Postprocessing Pipelines

Identify the active renderer, pipeline, and installed revision before adding a pass. The Three.js addon `EffectComposer` and pmndrs `postprocessing` / `@react-three/postprocessing` require WebGLRenderer. WebGPURenderer uses a node pipeline with `pass()` and `RenderPipeline` (called `PostProcessing` before r183 where available). Give one pipeline ownership of frame rendering and compare its output with direct rendering. [EffectComposer API](https://threejs.org/docs/pages/EffectComposer.html.md) · [RenderPipeline API](https://threejs.org/docs/pages/RenderPipeline.html.md)

Reuse the scene pass's depth for later effects. Check the installed `PassNode` for `getTextureNode('depth')`, `getViewZNode()`, or `getLinearDepthNode()`, according to the effect's expected depth representation. [PassNode API](https://threejs.org/docs/pages/PassNode.html.md) · [Depth reuse discussion](https://github.com/mrdoob/three.js/issues/33062)

Check node changes against the installed revision. [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) · [r186 release notes](https://github.com/mrdoob/three.js/releases/tag/r186)

- r179 replaced `TRAAPassNode` with `TRAANode` and changed setup. r180 changed the `DepthOfFieldNode` API. Check the matching tagged examples.
- r181 renamed `PassNode.setResolution()` to `setResolutionScale()` and moved GTAO output to `.r`.
- r185 made GTAO darker and wider. Recheck radius and scale. `AnamorphicNode` was removed in favor of bloom.
- r186 changed GTAO's distance model. `distanceExponent` and `distanceFallOff` no longer affect it. Fullscreen passes skip MSAA from r186.

Trace pass order, intermediate color space, precision, depth, and alpha. Apply tone mapping and display conversion once at the output boundary. Fix texture color-space tagging at the source. Use HDR values and an explicit threshold for selective bloom, compatible depth targets and camera planes for depth effects, and antialiasing that covers offscreen composition.

Resize owned passes and targets with viewport and quality changes. Budget full-resolution targets, scale expensive effects where needed, and dispose owned passes and targets when replacing the pipeline.

Compare effects enabled and disabled on a target device. Check bright and dark subjects, alpha edges, transparent canvas composition, HTML readability, resize, and frame cost.
