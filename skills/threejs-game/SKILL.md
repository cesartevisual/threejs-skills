---
name: threejs-game
description: "Build playable Three.js games: game loop and state, input actions, character controllers, follow cameras, collisions, spawning, HUD, pause, and playtests."
---

# Games and Playable Characters

Ship one playable loop first with one player action, a win or fail condition and a restart. Define explicit loading, menu, playing, paused and game-over states. Keep the HUD and menus in HTML and give state transitions clear focus targets.

- **Loop.** Give one scheduler ownership of updates and rendering. Advance simulation at a fixed step, cap catch-up and interpolate the previous and current poses for rendering. On `visibilitychange`, pause when hidden, clear held inputs and rebase the clock and accumulator before resuming. Preserve a pause the player requested.
- **Controls and camera.** Map keyboard and gamepad inputs to shared actions and sample them once per tick. Apply a gamepad dead zone and clear inputs on blur or disconnect. Use pointer lock after a user gesture for relative mouse motion. For third-person movement, resolve directions relative to camera yaw. Follow the interpolated pose and shorten the camera arm when it hits level geometry. See threejs-interaction for control and camera details.
- **Movement.** Use a fixed-step kinematic character controller for player-directed movement. Include gravity in desired movement and apply the swept displacement before stepping physics. Test grounding, slope limits, step height and ground snap. Drive locomotion from grounded state and resolved speed. See threejs-physics for collision and threejs-animation for locomotion.
- **Spawning.** Pool frequently spawned objects, reset state on reuse and dispose owned resources when the pool is retired.
- **Access and budgets.** Offer remappable controls, pause and reduced camera shake. Set a frame-time budget per target device. See threejs-accessibility and threejs-performance for details.
- **Playtest.** Seed randomness and script input by simulation tick. Check win or fail, restart, slopes, steps, camera clipping and tab resume. Measure frame time on target devices. See threejs-testing for fixtures and evidence.
