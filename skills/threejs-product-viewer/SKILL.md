---
name: threejs-product-viewer
description: "Build Three.js product viewers with material variants, camera presets, hotspots, configuration state, and image export."
---

# Product Viewers and Configurators

Map product option IDs to named meshes, materials or variants after inspecting model units and anchors. Keep price and availability in the application data layer. Represent selection, availability, reset and requested URL state in semantic HTML controls and summaries.

- **Options.** Edit instance-owned materials and share immutable textures. Accept async results only for the current choice and release stale assets. Check option combinations, rapid switching, failed assets and restored links as applicable.
- **Views.** Fit camera presets in wide and narrow layouts. Constrain orbit and zoom for useful framing, add reset and allow users to exit a drag. Anchor hotspots to stable model points and handle occlusion and behind-camera positions. Verify on mobile and under controlled lighting.
- **Capture.** Render at export dimensions and restore camera and renderer state afterward. Capture immediately or use a render target and readback. Check cross-origin content, overlay inclusion and framing. Confirm viewport, scissor and pixel-ratio math against the installed revision and backend. Since r186, `ArrayCamera` sub-camera viewports use target pixels on explicit render targets. From r187, WebGLRenderer stops scaling `setViewport()` and `setScissor()` by pixel ratio while a target is bound. Verify the exported pixel dimensions.
- **Appearance after upgrades.** Record the installed revision and backend. Re-baseline matched reference renders per Three.js revision and record the reason for each accepted visual change. Check PBR in r181 and r186, `RoomEnvironment` in r183, environment rotation in r184 and PMREM in r187.

[WebGLRenderer API](https://threejs.org/docs/pages/WebGLRenderer.html.md) · [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) · [r186 notes](https://github.com/mrdoob/three.js/releases/tag/r186)
