---
name: threejs-physics
description: "Integrate Rapier or another physics engine with Three.js, including colliders, character controllers, fixed timesteps, and render synchronization."
---

# Physics Integration

Check installed engine and integration versions. Use the existing engine and initialize its runtime before creating the world. Establish units, gravity, collider scale, and which system owns each transform.

Use a fixed timestep and a bounded accumulator. Cap substeps and decide whether to discard backlog after stalls. Interpolate physics poses for rendering as needed. Give one loop ownership of stepping. Reset elapsed time on tab resume. When Fiber 10 owns stepping, use its `physics` phase’s fixed 1/60 s delta. With raw Rapier, assign the step size to `world.timestep` and call `world.step()`. The first argument is an optional `EventQueue`. [Fiber 10 migration guide](https://github.com/pmndrs/react-three-fiber/blob/v10/docs/migration/v10.mdx#physics-runs-on-a-fixed-timestep) · [Rapier World](https://rapier.rs/javascript3d/classes/World.html#step)

Prefer primitive or compound colliders where they reproduce the interaction adequately. Check engine restrictions for dynamic triangle meshes, scaling, and convex hulls. Use continuous collision detection selectively for fast bodies after measuring its cost.

Move kinematic bodies through engine APIs; do not write render transforms and expect physics to follow. Apply forces/impulses at the intended cadence, and handle sleeping and collision event lifetime. Keep event processing from triggering duplicate UI actions.

For player-directed movement, prefer a kinematic capsule with the engine's character controller. Verify Rapier's `KinematicCharacterController` in the installed `@dimforge/rapier3d`. Configure offset, maximum slope, autostep, and snap-to-ground. Feed desired displacement into `computeColliderMovement()` each step, then read `computedMovement()` and `computedGrounded()`. Use a dynamic body for force-driven characters. [Rapier controller guide](https://rapier.rs/docs/user_guides/javascript/character_controller/) · [Rapier API](https://rapier.rs/javascript3d/classes/KinematicCharacterController.html)

Carry riders using platform motion and test stepping off. Align controller query filters with collider collision groups. On teleport or reset, clear cached movement and grounded state, reset interpolation, and clear velocity as appropriate.

Guard `@react-three/rapier` body refs after unmount to avoid a WASM panic. De-interleave positions before creating trimesh or hull colliders from indexed geometry. [Stale refs](https://github.com/pmndrs/react-three-rapier/issues/780) · [Interleaved positions](https://github.com/pmndrs/react-three-rapier/issues/781)

Release world objects and listeners on teardown. For collider changes, check full-speed impacts and resting contacts at the intended scale. For timestep changes, check low frame rates, tab resume, and resets. Verify replay on each claimed platform with the selected engine and configuration.

Check installed types and source alongside the [official documentation](https://rapier.rs/docs/user_guides/javascript/integration_parameters/) for version-specific APIs.
