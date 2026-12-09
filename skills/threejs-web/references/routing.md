# Task routing

Use the matching specialist directly for a focused task. Each name refers to an independently installable skill. If it is absent, consult the project's installed APIs or official documentation.

| Request | Start with |
| --- | --- |
| Complete 3D experience | threejs-web |
| Viewer or configurator | threejs-product-viewer |
| Playable game, character controller, game loop | threejs-game |
| Camera, transforms, resize | threejs-scene |
| Simple primitives (including exact dimensions), runtime geometry and repeated objects | threejs-geometry |
| Static mesh authoring with solid modeling, such as boolean cuts or multipart assemblies | threejs-geometry (Forma guide) |
| PBR, glass, texture color | threejs-materials |
| Studio setup, shadows, shadow changes after upgrades | threejs-lighting |
| Supplied GLBs, compression and model loading | threejs-assets |
| Clips, transitions, scroll motion | threejs-animation |
| Picking, dragging, controls, pointer lock, gamepad, follow camera | threejs-interaction |
| GLSL and custom shader effects | threejs-shaders |
| WebGPU, TSL, compute, GLSL-to-TSL ports, backend parity | threejs-webgpu |
| Bloom, AO, antialiasing | threejs-postprocessing |
| React Canvas, Drei, Suspense, Fiber renderer entry | threejs-r3f |
| Collisions and rigid bodies | threejs-physics |
| Particles, point clouds, Gaussian splats | threejs-particles |
| SSR, overlays, scrolling, multiple views | threejs-html |
| Keyboard, screen readers, motion | threejs-accessibility |
| Slow frames, memory growth, first-frame compile stalls | threejs-performance |
| Blank scene, flicker, failed rendering | threejs-debugging |
| Regression and visual evidence | threejs-testing |
| Build paths, hosting, decoder delivery | threejs-deployment |
| Version bumps, deprecation warnings, renamed APIs | threejs-upgrade |
| VR/AR and controller input | threejs-xr |
| Positional sound | threejs-audio |
| IFC, GIS, 3D Tiles, clipping, measurement | threejs-spatial-data |

Add a second skill when the task reaches another owner's work. For example, use `threejs-assets` if integrating a Forma export turns up a loader or deployment-path problem, and `threejs-accessibility` if picking needs an equivalent keyboard control. Pair `threejs-upgrade` with `threejs-webgpu` only when the request includes moving to WebGPURenderer; a plain version bump keeps the current renderer. Use the project's normal CSS workflow for styling beside an untouched canvas.
