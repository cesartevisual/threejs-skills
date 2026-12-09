---
name: threejs-animation
description: "Implement Three.js animation clips, skeletal animation, transitions, scroll timelines, and frame-independent motion."
---

# Animation and Timelines

Check the installed Three.js revision and addon source first. Assign each animated property to a clip, procedural update, scroll timeline, controls, or physics. Blend through one owner or hand off explicitly when multiple systems affect one transform.

Use elapsed time or delta in seconds rather than frame counts. Clamp large visual deltas after a tab resumes; physics needs its own fixed-step policy. Use frame-independent damping such as 1 - exp(-lambda * delta), with reusable scratch values.

Core `Timer` is available since r179. `Clock` was deprecated in r183. With `Timer`, call `connect(document)` at setup and `update()` once per frame before reading delta. Keep the installed clock on older revisions. Trace deprecations to their caller before editing, including addons and internals such as the `AudioListener` warning reported in r183. [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) · [Timer](https://threejs.org/docs/pages/Timer.html.md) · [AudioListener report](https://discourse.threejs.org/t/89980)

Create a mixer for the animated root. Inspect clip names and define loop, pause, finish, and transitions. Reset and play the destination for crossfades as needed. Blend idle, walk, and run by speed in one mixer. Use `setEffectiveWeight()` for blends and `crossFadeTo()` for transitions. `syncWith()` copies absolute `time` and `timeScale`. For unequal gait clips, set `phase = source.time / sourceDuration`, `target.time = phase * targetDuration`, and `target.timeScale = source.timeScale * (targetDuration / sourceDuration)`. The controller owns position. The mixer owns pose. Strip root motion or pass its displacement through the controller. [AnimationAction](https://threejs.org/docs/pages/AnimationAction.html.md)

For scroll, map normalized section progress to a defined timeline. Recalculate ranges on layout changes and handle reverse scrolling and jumps directly. Do not accumulate scroll deltas as if all input arrived continuously. Keep text readable and content reachable without the animated camera path.

Respect reduced-motion preferences by removing nonessential motion or presenting stable states. Suspend work when the scene is inactive where practical. Stop owned actions, remove mixer listeners, and uncache roots only after their actions stop.

Check changed timing at different frame rates and after backgrounding. Test clip changes in quick succession and scroll timelines in reverse and after jumps. Verify stable states with reduced motion.

Check installed types and source alongside the [official documentation](https://threejs.org/docs/pages/AnimationMixer.html.md) for version-specific APIs.
