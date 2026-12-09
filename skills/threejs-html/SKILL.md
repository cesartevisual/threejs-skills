---
name: threejs-html
description: "Integrate Three.js with responsive HTML, Next.js or other frameworks, scroll sections, overlays, and multiple views."
---

# Web and Framework Integration

For an HTML-only change, start with layout, stacking, and event routing. When mounting a canvas, create the renderer in the browser lifecycle and keep browser globals out of server module evaluation.

Reserve a stable canvas area in CSS and observe its container. Keep semantic headings, controls, forms, and searchable product information in HTML. Use the existing design system for loading, error, and fallback states. Lazy-load heavy 3D code when it is not needed for the initial view.

For canvas compositing, check the installed Three.js revision. WebGPURenderer changed premultiplied alpha in r185. Use an opaque `scene.background` or clear color by default. When HTML must show through, check transparent edges over light and dark content. [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) · [Three.js #33104](https://github.com/mrdoob/three.js/issues/33104)

Define pointer routing explicitly between overlays and the scene. Avoid a full-page invisible canvas intercepting links or touch scrolling. For scene-anchored labels, project world positions and handle behind-camera, occlusion, viewport clipping, and readable placement. For CSS3DRenderer and iframe overlays, account for scroll offsets on mobile and test after scrolling. [Three.js #32723](https://github.com/mrdoob/three.js/issues/32723)

For multiple product thumbnails, consider one shared renderer with scoped viewports or static previews instead of a context per card. Scissor rectangles and event coordinates must use the same view bounds. Pause or invalidate offscreen content according to actual motion requirements. Check the installed revision. WebGPURenderer already uses target pixels for ordinary render target viewports and scissors in r179. Since r186, `ArrayCamera` sub-camera viewports use target pixels on explicit render targets on both backends. Canvas output and internal postprocessing targets retain pixel-ratio scaling for sub-camera viewports. From r187, WebGLRenderer also skips canvas pixel-ratio scaling in `setViewport()` and `setScissor()` with a target bound. Recheck multi-view and offscreen math at a pixel ratio above 1 after upgrades. [r179 renderer source](https://github.com/mrdoob/three.js/blob/r179/src/renderers/common/Renderer.js#L1371-L1381) · [r186 ArrayCamera change](https://github.com/mrdoob/three.js/pull/34333/files) · [WebGL r187 change](https://github.com/mrdoob/three.js/pull/34460)

Check overlay actions and page scrolling at browser zoom and inside any nested scroll containers. For lifecycle changes, protect async cleanup during remounts and verify route re-entry and content availability after a renderer failure.

Check installed types and source alongside the [official documentation](https://threejs.org/docs/llms.txt) for version-specific APIs.
