---
name: threejs-scene
description: "Build or correct Three.js scene hierarchies, camera framing, coordinate transforms, and responsive renderer lifecycles."
---

# Scenes, Cameras, and Math

For framing, inspect the actual container, world scale, handedness, up axis, and camera type. For multiple views, prefer one renderer with viewports and scissors when the views can share resources.

Separate imported model transforms from interaction pivots using groups. Distinguish local and world coordinates; update world matrices before synchronous bounds or coordinate queries when transforms just changed. Since r185, `updateWorldMatrix()` honors `matrixWorldNeedsUpdate`. Set it to `true` after directly editing `matrix` with `matrixAutoUpdate` disabled. Use quaternion interpolation for orientations and reusable vectors in hot paths. Avoid repeatedly converting between Euler angles and quaternions.

Choose the view orientation, target, and desired subject occupancy. Fit world-space bounds in that view against both horizontal and vertical fields of view for perspective, or both frustum spans for orthographic. Set a positive near plane for perspective and limit the far plane to the useful depth range. Orthographic near may be zero. Update the projection matrix after changing projection settings and synchronize any control target.

Observe the canvas container with ResizeObserver. Skip zero sizes and resize and refit when valid dimensions return. Preserve CSS layout and budget drawing-buffer pixel ratio. Update camera aspect or frustum, renderer, and size-dependent targets together. Since r187, WebGLRenderer uses target pixels in `setViewport()` and `setScissor()` with a target bound. Test at pixel ratios above 1.

Use one render-loop owner. `setAnimationLoop()` integrates with XR and initializes WebGPURenderer on r181+. For on-demand rendering on r181+, `await renderer.init()` before rendering.

`Clock` is deprecated since r183. Use core `Timer` on r179+ or keep the installed `Clock` on older revisions. Call `timer.update()` once per frame and connect it with `timer.connect(document)` to avoid large deltas after a hidden tab.

Stop the loop, disconnect observers, remove listeners, and release the timer, owned scene resources, and renderer. Since r186, call `super.dispose()` when overriding `Object3D.dispose()`.

For framing changes, check wide and tall subjects during sidebar or portrait resize and after hiding and showing the container. Confirm occupancy and orientation as well as containment. For lifecycle changes, check repeated mounts.

Check installed types and source alongside the [PerspectiveCamera](https://threejs.org/docs/pages/PerspectiveCamera.html.md), [Timer](https://threejs.org/docs/pages/Timer.html.md), and the [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) for version-specific APIs.
