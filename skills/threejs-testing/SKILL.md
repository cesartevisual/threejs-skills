---
name: threejs-testing
description: "Test Three.js features with browser checks, deterministic visual fixtures, lifecycle tests, and device-specific evidence."
---

# 3D Testing and Visual QA

Choose observable acceptance checks for the change, such as framing after resize, correct selection, recovery from load failure, or cleanup on navigation. Test pure coordinate transforms, selection mapping, timestep policies, and reducers in isolation when applicable. Use the production build in a browser for GPU integration.

For generated code, parse every module with `node --check` or the project build and resolve every import, including named exports, against installed packages using the project's build configuration.

Seed randomness, fix the camera, viewport, and pixel ratio, and pause or seek animation to a known time. For games, run seeded, fixed-step playtests with scripted input. Wait for asset readiness and a rendered frame before capturing. Collect console and network failures with screenshots.

After renderer initialization, log and assert the actual backend using flags verified in installed source. Distinguish WebGPU from the WebGL2 fallback. Headless CI may select a different backend across runs. [Three.js #33559](https://github.com/mrdoob/three.js/issues/33559)

Keep visual baselines by installed Three.js revision and backend. On upgrades, review the diffs and re-baseline with a recorded reason.

Use screenshot tolerances for driver-dependent pixels. Inspect for cropping, contrast, shadow defects, overlay occlusion, and loading remnants. Exercise relevant failure and device states, including rapid asset swaps, hidden-to-visible sizing, touch, reduced motion, and unsupported rendering.

Report what passed, failed, or was unavailable and name the actual backend and device. A mock covers application behavior. Mobile performance, XR support, and assistive-technology behavior require their relevant device or runtime evidence.

Check the installed runner against the [Playwright snapshot docs](https://playwright.dev/docs/test-snapshots) when using Playwright.
