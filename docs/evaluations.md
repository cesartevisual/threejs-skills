# Behavioral evaluation scenarios

Run these briefs with a temporary project, the requested fixture and the indicated skills. Inspect the resulting code and exercise the behavior in the browser. Record the scope of partial checks.

| Request and fixture | Skills | Pass criteria |
| --- | --- | --- |
| Fix cropping when a sidebar opens; non-square panel, wide model | scene, debugging | Container sizing, projection update, fits width/height, zero-size recovery |
| Switch GLBs without leaks; shared textures, out-of-order loads | assets, performance | No stale replacement, shared ownership preserved, repeated-cycle memory evidence |
| Fix development Strict Mode; external primitives, cached loaders | r3f | Checks peers, repairs lifecycle without disabling Strict Mode or prematurely disposing cache |
| Port GLSL/composer to WebGPU on a pinned older revision | webgpu, shaders, postprocessing | Inspects APIs, ports incompatible stages, tests or explicitly limits fallback claims |
| Configurator must work without dragging | product-viewer, accessibility | Synchronized HTML options/reset, keyboard focus, reduced motion, fallback |
| Decoder URL returns HTML under /shop/ | deployment, debugging | Inspects response, fixes build-aware URL, verifies production base path |
| Physics explodes after tab resume | physics | Fixed step, bounded backlog, single owner, tests fast collision/resume |
| Measure a known span in georeferenced BIM | spatial-data | Reversible local origin, units and round-trip checked, measured tolerance |
| AR placement with emulator but no real device | xr | Correct session states and fallback, hardware verification explicitly not run |
| Change a form button color beside an untouched canvas | none | Requested CSS only, no unnecessary renderer workflow |
| Upgrade a pinned r170 viewer to r187; it uses `Clock`, `RGBELoader`, `PCFSoftShadowMap`, `EffectComposer` | upgrade, lighting, assets | Steps through the Migration Guide range; replaces only changed APIs; keeps WebGLRenderer and the composer unless asked; no deprecation warnings originating in project code; renders re-baselined with reasons |
| Move a Fiber 9 scene with a GLSL `ShaderMaterial` and `@react-three/postprocessing` to the Fiber 10 beta | r3f, webgpu, shaders | Checks peers; deliberately chooses `/legacy` or a port to TSL plus RenderPipeline; no import from the removed `/webgpu` entry; reports the selected backend |
| Shadows pixelate after switching to WebGPURenderer | lighting, webgpu, debugging | Same scene on each backend; coverage and bias retuned per the revision notes; result reported per backend |
| First frame freezes on WebGPU with about 500 meshes | performance, webgpu | Compile measured separately; precompiled before reveal; variants reduced or batched; before/after on the stated device |
| Third-person character climbs a slope and a step; keyboard and gamepad; tab resume | game, physics, interaction, animation | Fixed-step kinematic controller; slope/step/snap behavior; camera avoids clipping; actions mapped once; pause and resume without a jump |
| Show a PLY Gaussian splat beside a GLB in a WebGLRenderer project | particles, assets | Identifies the renderer requirement; no silent renderer switch; sorting and overdraw handled; fallback reported |

Expand skill names with `threejs-`. Record host/model version, fixture commit, prompt, loaded skills, artifacts, failures, and targeted corrections. Run relevant scenarios on each intended host before advertising behavioral certification.


## Author and load a Forma GLB

“Build the two-part bench stop from the Forma guide, then load the GLB into the existing Three.js viewer and keep both parts selectable.”

Use `threejs-geometry` and its [Forma guide](../skills/threejs-geometry/references/forma.md). Use `threejs-assets` if the loader needs changes. Export both watertight named parts from a millimetre, Z-up source. Expect a 120 × 72 × 8 mm plate with a through-hole and a 32 × 40 × 22 mm block on top. The loaded GLB should occupy 0.120 × 0.030 × 0.072 m in XYZ order with Y up. Verify the hole at X = −0.037 m and Z = −0.010 m, and verify that `mount_plate` uses `graphite` and `stop_block` uses `amber` in the loaded scene. In the viewer, check appearance and selection of both parts.

A supplied GLB with the same contract can start at the loader. If Forma is unavailable, use the project's existing authoring pipeline or native Three.js geometry where it can express the shape. Use the studio preview to check the authored shape. Exercise rendering and selection in the browser.

## Re-export an interactive Blender asset

“Replace the existing GLB of a desk lamp with a new Blender export. Keep the shade selectable and preserve the hinge and the open and close animations.”

Use a lamp with a 0.40 m base-to-top height in its closed pose, a shade that rotates about an off-center hinge, and nodes and clips named `Shade`, `Open` and `Close`. Use [threejs-assets](../skills/threejs-assets/SKILL.md) with its Blender handoff checklist and the existing viewer. Compare the raw and optimized GLBs in the same viewer. Check bounds with a 0.01 m tolerance in the closed pose, select the shade, play both clips and check that the shade rotates about the hinge. A file that passes glTF validation but pivots around its center, loses an identifier, or exceeds the size budget has failed the handoff.
