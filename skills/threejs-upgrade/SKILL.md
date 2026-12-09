---
name: threejs-upgrade
description: "Upgrade Three.js or React Three Fiber versions, fix deprecation warnings, and verify renamed APIs, removed addons, and visual changes after a version bump."
---

# Revision Upgrades and Deprecations

Record the installed and target versions of `three`, `@types/three`, React Three Fiber, Drei, postprocessing and Rapier packages used by the project. Use the lockfile and installed exports to check resolved versions, peer ranges and duplicate Three.js copies. Record whether the request authorizes a version bump. Change versions only when asked.

- **Plan.** Read every Migration Guide section between the installed and target revisions and the corresponding release notes. Check renamed symbols and addon paths against the installed or target package. Keep the renderer, framework and postprocessing pipeline unless the request includes a migration. Use threejs-webgpu for a requested renderer migration and threejs-r3f for Fiber changes, including any requested move to Fiber 10.
- **Fix warnings at the source.** Trace each warning to project code, a dependency or Three.js internals. Edit project code. For dependency or internal warnings, use a compatible upgrade or pin when authorized and report the remaining warning and its owner. For code supporting multiple revisions, detect the API. Prefer core `Timer` when exported (since r179) and fall back to `Clock` for older supported revisions. `Clock` is deprecated since r183. With `Timer`, call `update()` before reading the delta.
- **Compare and verify.** Capture before and after renders with matched camera, assets, lighting, display settings and backend. Check PBR (r181, r186), WebGPU shadow bias, `RoomEnvironment` and sky gamma (r183), environment rotation (r184), WebGPU alpha (r185) and PMREM (r187). Record why each accepted baseline moved. Run typecheck, build and a production preview. Check visual parity, compare frame times on the same device and verify that the console has no project-owned deprecations. Report remaining warnings and any checks you could not run.

[Revision checklist and official sources](references/revisions.md)
