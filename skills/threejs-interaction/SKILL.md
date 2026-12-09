---
name: threejs-interaction
description: "Implement Three.js pointer picking, orbit, first-person and follow cameras, pointer lock, gamepad and touch input, object dragging, selection, and synchronized HTML controls."
---

# Picking and Controls

Check installed Three.js APIs first. Choose the gesture owner and preserve page scrolling outside the viewer. Route equivalent pointer, touch, keyboard, and HTML actions to shared application state. Key selection by stable IDs and resolve instance indices against current data.

Convert client coordinates using the actual event viewport rectangle: x = 2 * (clientX - left) / width - 1; y = 1 - 2 * (clientY - top) / height. For scissored views use that view's rectangle. Ignore zero-sized views. Raycast only relevant roots/layers and account for descendants, instance IDs, and front/back-face behavior.

Distinguish a click from a drag using travel thresholds. Use pointer capture when dragging beyond the canvas; handle pointercancel and lost capture. Temporarily suspend orbit controls while object manipulation owns the gesture, then restore them on every exit path.

For drag planes and transform gizmos, convert world results into the object's parent space. Scale constraints and hit tolerances to the use case. Visible shader deformation may not match CPU raycasting; use proxy geometry or another picking method when needed.

Map keyboard, gamepad, touch, and pointer input to named actions sampled once per update. Poll `navigator.getGamepads()`, handle connect/disconnect, and apply dead zones. Clear stale input on blur or disconnect. Scope `touch-action: none` to the touch-stick area. [Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API/Using_the_Gamepad_API)

Request pointer lock from a user gesture with `PointerLockControls` or the browser API. Handle `pointerlockchange` and `pointerlockerror`, let Escape release the lock, and offer drag-to-look. r184 changed `FirstPersonControls` interaction and mobile support. [Pointer lock](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_Lock_API) · [Controls](https://threejs.org/docs/pages/PointerLockControls.html.md) · [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide#183--184)

Damp a third-person follow camera with a frame-independent factor such as `1 - Math.exp(-rate * delta)`. Raycast from the target to the desired camera position and pull the camera in before obstructions. Use an installed BVH such as [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) for dense-mesh raycasts and shape queries.

Throttle expensive hover work to rendered frames, reuse allocations, and dispose controls and listeners. Check picking in an offset view, instance selection after list updates, and drag recovery after touch cancellation. For transformed objects, verify movement under the actual parent transform.

[Raycaster API](https://threejs.org/docs/pages/Raycaster.html.md)
