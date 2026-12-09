---
name: threejs-xr
description: "Implement Three.js VR or AR sessions, XR input, reference spaces, hit testing, and session lifecycle."
---

# WebXR

Check the installed Three.js revision and verify XR on the selected renderer and actual backend, including any WebGL2 fallback. Confirm a secure context and target browser/headset. Detect support for the requested VR or AR mode before offering entry. Request the session from a user gesture. For custom entry on the native WebGPU backend since r185, include `webgpu` in `requiredFeatures`. `renderer.xr.setSession()` rejects a session without that feature enabled. Request nonessential features such as `camera-access` via `optionalFeatures` only when needed. Omit camera access on affected Android Chrome 147 builds. [r185 XR session validation](https://github.com/mrdoob/three.js/blob/r185/src/renderers/common/XRManager.js#L738-L748) · [Camera access specification](https://immersive-web.github.io/raw-camera-access/) · [Chrome crash report](https://github.com/mrdoob/three.js/issues/33404)

Let the XR-compatible renderer loop own session frames and poses. Use XR cameras/reference spaces rather than overwriting their pose with ordinary orbit controls. Establish meters, world origin, and floor assumptions; handle reference-space reset.

r186 fixed WebXR transmission and added WebGPU XR MSAA support. Since r187, the XR camera takes its transform and projection from the first sub-camera. Check constructor errors and PCVR pose drift against the installed revision and headset runtime. [r186 release](https://github.com/mrdoob/three.js/releases/tag/r186) · [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide#186--187) · [Constructor report](https://github.com/mrdoob/three.js/issues/33121) · [PCVR drift](https://github.com/mrdoob/three.js/issues/34343)

Separate target-ray input from grip/controller models. Define select, squeeze, handedness, disconnect, and hand-tracking behavior as needed. For AR hit testing, handle missing hits and choose intentional placement confirmation rather than continuously teleporting content.

Provide entry, exit, unsupported, denied, and interrupted states. On the XR manager’s `sessionend`, restore desktop controls and reset session state, including the placement preview and last hit. Cancel hit-test sources and release session-owned listeners and resources. [XR manager source](https://github.com/mrdoob/three.js/blob/r187/src/renderers/common/XRManager.js) Keep asset and shadow/effect costs within the headset's frame requirements; test comfort, text legibility, and locomotion choices.

Use emulation to check repeated entry and exit for stale state and leaks. Offer a desktop fallback. Verify tracking, input, placement, and comfort on target hardware and report when hardware verification was skipped. [Re-entry report](https://github.com/pmndrs/xr/issues/490) · [Layer leak](https://github.com/pmndrs/xr/issues/501) · [Hand model leak](https://github.com/pmndrs/xr/issues/502)

Check installed types and source alongside the [official documentation](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API) for version-specific APIs.
