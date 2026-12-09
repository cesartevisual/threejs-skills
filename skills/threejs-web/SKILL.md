---
name: threejs-web
description: "Plan and implement complete Three.js web experiences, or select focused skills for an existing 3D feature."
---

# Three.js Web Projects

- For a focused defect or change, start with the affected feature's skill. Use the optional [routing table](references/routing.md) if the owner is unclear. A CSS change beside an untouched canvas follows the project's normal CSS workflow.
- Use the native `threejs-geometry` workflow for simple dimensioned primitives and runtime geometry. Use its optional Forma guide when authoring a static mesh asset that needs solid modeling, such as a boolean cut or a multipart assembly. Load a supplied GLB through the existing asset pipeline.
- For a version bump or deprecation warnings, start with `threejs-upgrade`. For a playable game, start with `threejs-game`.
- Look up version-sensitive APIs in the installed package first (`node_modules/three/src` and `examples/jsm`). The pages at `https://threejs.org/docs/pages/<Class>.html.md` and `https://threejs.org/docs/llms.txt` describe the latest release.
- For a complete experience, identify the visible outcome, stack, assets, interactions and target devices. Inspect the current routes, styles, canvas owner and renderer. Build a small working slice with one subject, responsive framing, one interaction and a loading/error state before expanding it.

Keep core actions in semantic HTML. Define sizing, resource ownership, motion preferences and fallback behavior where the experience needs them. Test rendering, resize and interaction in the browser, and report device or fixture limits. Keep the project's installed versions and framework. If a specialist is absent, use the installed source, then [llms.txt](https://threejs.org/docs/llms.txt).
