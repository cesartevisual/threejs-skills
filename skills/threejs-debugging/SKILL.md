---
name: threejs-debugging
description: "Diagnose Three.js black canvases, missing meshes, wrong colors, flicker, picking bugs, and context loss."
---

# Rendering Diagnostics

Record the symptom and the shortest repeatable trigger. Capture console and network failures, installed revision, and active backend before editing. Use the [symptom tree](references/diagnostics.md) when the first checks leave multiple plausible causes.

- Blank canvas or missing mesh. Check container and drawing-buffer size, renderer creation, and a rendered frame. Inspect camera framing, visibility, layers, and finite transforms. Swap only the subject to an unlit material to isolate lighting.
- Cropping after a layout change. Compare container and drawing-buffer sizes before and after the change. Use threejs-scene for projection updates, two-axis fitting, and zero-size recovery.
- Import or export missing. Before editing logic, resolve each `three`, `three/addons/…`, `three/webgpu`, and `three/tsl` import against the installed package's `exports` and files. `ContactShadows` comes from drei. `three/addons/nodes/Nodes.js` is absent in r187.
- Multiple instances of Three.js. Trace duplicate package copies with threejs-deployment.
- Deprecation warning. Record the installed revision and trace the warning to application or dependency code. Use threejs-upgrade.
- WebGPU. After initialization, confirm the active backend using flags verified in installed source. Read WGSL and pipeline errors in the console, where uncaptured GPU errors are surfaced since r185. Use the Inspector where available.
- Device-specific rendering failure. Reproduce on the affected device before editing, such as for black or magenta PMREM output on Mali-G76 since r187 and WebGPU shadow crashes on Android.
- Failed asset. Inspect status and response body, then check CORS, decoder URLs, and the build base. A successful status can return an HTML fallback for a GLB URL.
- Wrong color. Trace texture color space through lighting, tone mapping, and output conversion.
- Flicker. Check coplanar surfaces, depth precision, transparent sorting, and duplicate render loops or transform writers.
- Picking. Check coordinates relative to the active canvas view, matrices, layers, instance IDs, and whether GPU deformation diverges from CPU geometry.

Isolate one variable at a time and keep errors visible. For context or device loss, verify a bounded recovery path. Repeat the original trigger and adjacent states that share the fix. Report the evidence for the cause.

Check the [Three.js docs](https://threejs.org/docs/) against installed source for revision-specific behavior.
