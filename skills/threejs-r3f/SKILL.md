---
name: threejs-r3f
description: "Build or fix React Three Fiber scenes, Drei helpers, Suspense loading, events, React lifecycle, and Fiber 9 or 10 renderer setup (WebGPU or /legacy)."
---

# React Three Fiber and Drei

Read the installed Fiber and React majors and companion versions. Verify peer ranges and follow the matching [renderer instructions](references/renderers.md). Fiber 9 defaults to WebGLRenderer. Fiber 10 beta.1 defaults to WebGPURenderer and uses `@react-three/fiber/legacy` for WebGLRenderer. Audit every WebGL-only dependency before keeping the WebGPU entry. Preserve installed versions and entries unless the user requests a change.

Let Canvas own the renderer and loop unless an intentional custom integration requires otherwise. Use Fiber hooks within Canvas descendants. Keep browser-only canvas code behind the framework's client boundary; preserve server-rendered product content outside it.

Use declarative scene ownership and refs for continuous mutations in useFrame. Avoid React setState for per-frame motion; reserve state for meaningful UI transitions. Memoize expensive imperative resources when needed, with explicit release rules. Hook selectors reduce irrelevant subscriptions but do not make nested mutable Three.js values reactive.

Wrap async content in Suspense and error boundaries. Loader caches may share geometry, textures, and materials; do not mutate or dispose shared entries as if they were instance-owned. Primitives and externally supplied resources need explicit lifecycle handling. Clone scene instances, and use skeleton-aware clones for skinned models.

Use demand rendering for mostly static scenes only when all imperative changes and ongoing damping trigger invalidation. Inspect Drei helper behavior before adding a duplicate loop or control update. A positive useFrame priority takes over rendering. Identify the callback that renders each frame. On Fiber 10 alphas, one `frameloop="demand"` canvas could freeze the others. Check each canvas independently. [Fiber #3852](https://github.com/pmndrs/react-three-fiber/issues/3852)

Keep Strict Mode enabled and check remount ownership and React Refresh. Before Fiber 10 beta.1, Refresh could retain unmounted roots. Confirm the resolved version. Cancel pending work at unmount and guard `RigidBody` callbacks by mount lifetime. In Rapier 2.2.0, calling a stale ref can panic the WASM world. [Fiber beta.1 notes](https://github.com/pmndrs/react-three-fiber/releases/tag/v10.0.0-beta.1) · [Rapier #780](https://github.com/pmndrs/react-three-rapier/issues/780)

For loading, try rapid switches and a failed load. For events, check propagation across overlapping meshes and equivalent HTML actions. For demand rendering, verify idle frames stop and imperative changes wake rendering.

Check installed Fiber and Drei types and source alongside the [official documentation](https://r3f.docs.pmnd.rs/).
