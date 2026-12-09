# Sources and attribution

Inspected the user-supplied OpenAEC Foundation `Three.js-Claude-Skill-Package-master`, package version 1.1.0. Its taxonomy informed coverage. Its README, renderer skill, and React Three Fiber skill were inspected; instructions and code were not copied into this collection. The original local package remains unchanged.

The new collection favors task-specific decisions over universal ALWAYS/NEVER rules and does not inherit the reference's broad r160+ compatibility claim.

The installation-first README and simpler repository presentation also take inspiration from [GSAP Skills](https://github.com/greensock/gsap-skills). No GSAP instructions or plugin manifests were copied.

## Packaging references

Checked September 10, 2026:

- [Agent Skills specification](https://agentskills.io/specification): frontmatter and folder structure.
- [Claude Code](https://code.claude.com/docs/en/skills): discovery and invocation.
- [Codex](https://learn.chatgpt.com/docs/build-skills): `.agents/skills`, progressive disclosure, invocation.
- [Cursor](https://cursor.com/docs/skills): `.cursor/skills` and compatible directories.

## Technical references

- [Three.js API](https://threejs.org/docs/) and [manual](https://threejs.org/manual/): resolve APIs against installed revisions.
- [WebGPURenderer](https://threejs.org/docs/pages/WebGPURenderer.html) and [TSL](https://threejs.org/docs/pages/TSL.html): backend and shader guidance.
- [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html), [Material](https://threejs.org/docs/pages/Material.html), [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html), [AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html), [Raycaster](https://threejs.org/docs/pages/Raycaster.html): feature APIs.
- [Fiber introduction](https://r3f.docs.pmnd.rs/getting-started/introduction) and [migration guide](https://r3f.docs.pmnd.rs/tutorials/v9-migration-guide): React/Fiber coupling. Direct retrieval was unreliable; indexed official excerpts were available. Skills require installed peer checks instead of freezing version recommendations.
- [Rapier integration parameters](https://rapier.rs/docs/user_guides/javascript/integration_parameters/): stepping behavior.
- [MDN WebXR](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API): capability/session constraints.

Individual skills link further official documentation for implementation-time lookup. Links do not imply that every page or device combination was tested. Some Three.js manual URLs could not be retrieved; use the index or installed source if a deep link moves.

## Demand signals and API references (checked December 2026)

Every URL below returned HTTP 200 on December 8, 2026. Skills still put the installed package first; these pages describe the latest release or a point-in-time discussion.

- **Three.js API changes.** [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) and release notes for [r185](https://github.com/mrdoob/three.js/releases/tag/r185), [r186](https://github.com/mrdoob/three.js/releases/tag/r186) and [r187](https://github.com/mrdoob/three.js/releases/tag/r187).
- **Docs for agents.** [llms.txt](https://threejs.org/docs/llms.txt), [llms-full.txt](https://threejs.org/docs/llms-full.txt) and Markdown API pages such as [WebGPURenderer](https://threejs.org/docs/pages/WebGPURenderer.html.md), [TSL](https://threejs.org/docs/pages/TSL.html.md) and [Timer](https://threejs.org/docs/pages/Timer.html.md), added in [three.js#32673](https://github.com/mrdoob/three.js/pull/32673).
- **Top three.js issues.** TSL roadmap [#30849](https://github.com/mrdoob/three.js/issues/30849); WebGPURenderer performance [#26673](https://github.com/mrdoob/three.js/issues/26673); raw shaders on WebGPU [#29781](https://github.com/mrdoob/three.js/issues/29781); slow material init [#33821](https://github.com/mrdoob/three.js/issues/33821); first-frame stutter [#33685](https://github.com/mrdoob/three.js/issues/33685); transparent-background blending [#33104](https://github.com/mrdoob/three.js/issues/33104); environment and shadow parity [#32870](https://github.com/mrdoob/three.js/issues/32870), [#32698](https://github.com/mrdoob/three.js/issues/32698); texture-swap recompiles [#34393](https://github.com/mrdoob/three.js/issues/34393); pipeline limits [#34672](https://github.com/mrdoob/three.js/issues/34672); module-relative decoder URLs [#34627](https://github.com/mrdoob/three.js/issues/34627); InstancedMesh sorting [#27170](https://github.com/mrdoob/three.js/issues/27170); splat sorting [#34256](https://github.com/mrdoob/three.js/issues/34256); Android AR camera access [#33404](https://github.com/mrdoob/three.js/issues/33404); WebGPU tests in CI [#33559](https://github.com/mrdoob/three.js/issues/33559).
- **Upgrade friction elsewhere.** `Clock` deprecation reports in [Tresjs/tres#1365](https://github.com/Tresjs/tres/issues/1365) and [sparkjsdev/spark#385](https://github.com/sparkjsdev/spark/issues/385).
- **React Three Fiber.** [Fiber 9 migration guide](https://github.com/pmndrs/react-three-fiber/blob/master/docs/tutorials/v9-migration-guide.mdx), [Fiber 10 migration guide](https://github.com/pmndrs/react-three-fiber/blob/v10/docs/migration/v10.mdx) and [v10.0.0-beta.1 notes](https://github.com/pmndrs/react-three-fiber/releases/tag/v10.0.0-beta.1).
- **Known ecosystem gaps.** Drei WebGPU [Text](https://github.com/pmndrs/drei/issues/2588), [MeshDiscardMaterial](https://github.com/pmndrs/drei/issues/2660) and [BlurPass](https://github.com/pmndrs/drei/issues/2811); [react-three-rapier for Fiber 10](https://github.com/pmndrs/react-three-rapier/issues/789).
- **Splats and tiles.** [Spark](https://github.com/sparkjsdev/spark) and [3DTilesRendererJS](https://github.com/NASA-AMMOS/3DTilesRendererJS).
- **Forum threads.** Upgrades: [Clock to Timer](https://discourse.threejs.org/t/90704), [assets turn black](https://discourse.threejs.org/t/93080). TSL: [`Fn()`](https://discourse.threejs.org/t/88894), [porting `vMapUv`](https://discourse.threejs.org/t/88730), [`positionLocal`](https://discourse.threejs.org/t/90148), [defines](https://discourse.threejs.org/t/89105). Shadows: [pixelation in 0.182](https://discourse.threejs.org/t/88746), [acne on WebGPURenderer](https://discourse.threejs.org/t/89043), [point-light shadows on r182](https://discourse.threejs.org/t/88891), [CSM with metallic glTF](https://discourse.threejs.org/t/94231). Games: [character controller](https://discourse.threejs.org/t/character-controller/89137). Tiles: [memory use](https://discourse.threejs.org/t/90078).
- **Competing collections.** [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills), [dgreenheck/webgpu-claude-skill](https://github.com/dgreenheck/webgpu-claude-skill) and [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) were reviewed for coverage only. No instructions, code or wording were copied.
