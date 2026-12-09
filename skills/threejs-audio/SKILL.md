---
name: threejs-audio
description: "Add Three.js spatial audio, user-controlled playback, listener movement, and audio lifecycle handling."
---

# Spatial Audio

Start or resume audio from a user interaction and handle autoplay rejection without interrupting the scene. Expose mute and volume in HTML, with a text equivalent for essential information.

Attach the listener to the active viewpoint and handle camera changes without duplicating listeners or output paths. For positional sources, choose distance/rolloff and directional cones in the scene's units. Model wall occlusion separately when the scene needs it.

Load and decode asynchronously with explicit failure and stale-result handling. Bound concurrent sources and reuse buffers where appropriate. Avoid replaying a sound on every frame of a collision; trigger from meaningful state transitions.

Coordinate pause, visibility changes, route transitions, and XR session transitions with playback. Stop and disconnect owned sources, detach listeners, and keep shared AudioContexts open.

For playback changes, check blocked autoplay, first interaction, mute persistence, retriggers, and remounts. For spatial changes, verify moving-camera attenuation and perceived volume on real output devices.

Check installed types and source alongside the [official documentation](https://threejs.org/docs/pages/PositionalAudio.html) for version-specific APIs.
