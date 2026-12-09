# Validation

## Package checks

Run from the repository root with Python 3.10 or newer.

```sh
python3 .github/validate.py
```

The validator reads SKILL.md files directly and checks names, descriptions, nonempty instructions, README listings, self-contained references, and local documentation links. GitHub Actions runs the same command. Installation requires no Python.

## Historical installation evidence

All 24 skills were installed with Skills CLI 1.5.25 for Claude Code, Cursor, and Codex. Public installation was checked with tokens, Git credential helpers, global/system Git configuration, and interactive authentication disabled. Installed skill files and references matched source bytes at the time. Installation from a local checkout was also checked in a fresh temporary project with all three agent targets after packaging simplification.

## Standalone geometry installation on December 5, 2026

Skills CLI 1.5.26 copied only `threejs-geometry` into a fresh local project's Codex skill directory. From the temporary project, the command was `skills add /path/to/threejs-skills --agent codex --skill threejs-geometry --copy -y`. The installed `SKILL.md` and `references/forma.md` both matched their source files byte for byte.

## Forma and sidebar checks on December 5, 2026

- **Fixture and guidance.** Extracted `bench-stop.forma` from the published guide in a fresh temporary directory. Used the Forma evaluation request with `threejs-geometry` and its reference and used `threejs-scene` for the sidebar acceptance criteria. Checked the GLB through an existing Three.js r170 installation with its `GLTFLoader` in Node. [Forma guide](../skills/threejs-geometry/references/forma.md) · [Evaluation briefs](evaluations.md)
- **Authoring.** Forma 0.4.5 ran `forma-3d eval --strict --scene --out bench-stop.glb --render bench-stop.png < bench-stop.forma`. Both parts reported `WT=ok NM=0 B=0`, with genus 1 for the 120 × 72 × 8 mm plate and genus 0 for the 32 × 40 × 22 mm block. Export produced the GLB and a studio PNG. GLB SHA-256 was `31cfd256e914713ed3c215f16cbffb1bacce593d6f9268dd58c035d57afa4afe`.
- **GLB integration.** The loader returned exactly two mesh nodes, `mount_plate` using `graphite` and `stop_block` using `amber`. World bounds matched 0.120 × 0.030 × 0.072 m in XYZ order, with the block above the base along Y. Downward ray probes hit each part and passed through the offset hole at X = −0.037 m, Z = −0.010 m. The mirrored hole position hit solid plate.
- **Sidebar cropping.** A CPU harness projected the loaded asset's world bounding-box corners at 960 × 520, at 520 × 520 to model an open sidebar, and at 360 × 640 portrait. Updating only the projection at 520 × 520 produced normalized horizontal extent 1.421, outside the visible range of −1 to 1. Fitting both axes held the maximum absolute horizontal or vertical coordinate at 0.900 across all sizes while preserving the view orientation and keeping depth in range. A 0 × 0 resize preserved the last valid camera state, and fitting recovered when the viewport returned at 420 × 560.
- **Scope.** The smoke produced a studio PNG and measured scene and camera math. Headless browsers failed to start in the shell sandbox. Browser-rendered appearance, actual sidebar layout/resize events, UI input and target-device behavior remain unverified. A routing review of the HTML-only brief selected the normal CSS workflow.

## Revision-upgrade coverage checks on December 8, 2026

What ran:

- **Validator.** `python3 .github/validate.py` reported "Validated 26 skills and local documentation links".
- **Standalone installation.** Skills CLI 1.10.1 installed `threejs-upgrade` and then `threejs-game`, each into its own fresh temporary project, with `skills add /path/to/threejs-skills --agent codex --skill <name> --copy -y`. `threejs-upgrade/SKILL.md`, `threejs-upgrade/references/revisions.md` and `threejs-game/SKILL.md` matched their sources byte for byte (`cmp`).
- **Export verification against three 0.187.0.** The npm tarball was unpacked into a fresh temporary directory and read as data. These were present: `Timer` (exported from core), `HDRLoader`, `RenderPipeline`, `PCFShadowMap`, `BatchedMesh`, `positionGeometry`, `ClusteredLighting`, `LightProbeGridWebGL`, `TRAANode`, `CubeRenderTarget`, `TextureSource`, `USDLoader`, `Object3D.dispose()`, `pixelationPass`, and the addon paths `inspector/Inspector.js`, `lights/SunLight.js`, `objects/GaussianSplat.js`, `libs/draco/` and `libs/basis/`. The package `exports` map lists `.`, `./addons/*`, `./examples/jsm/*`, `./webgpu` and `./tsl`. As the skills state, `three/addons/nodes/Nodes.js`, `AnamorphicNode`, `TiledLighting` and `RGBMLoader` are absent, and `waitForGPU()` only logs a removal error.
- **Links.** Every Three.js docs, GitHub and forum URL added to [sources](sources.md) returned HTTP 200, including `llms.txt` and the `.html.md` API pages.
- **Scenario reviews.** These were routing and content reviews of the repository's skills, without generated code. For the r170 → r187 upgrade [evaluation](evaluations.md), `threejs-web` routes the request to `threejs-upgrade`. Its checklist covers `Clock` → `Timer` (r183), `RGBELoader` → `HDRLoader` (r180) and `PCFSoftShadowMap` (r182/r186), and it keeps `EffectComposer` for a WebGL upgrade. `threejs-lighting` and `threejs-assets` carry the matching notes. For the third-person character scenario, `threejs-game` covers the fixed-step kinematic controller, slope/step/snap tests, camera-arm clipping, shared keyboard/gamepad actions and `visibilitychange` resume. `threejs-physics`, `threejs-interaction` and `threejs-animation` cover the details.
- **Earlier scenario reviews.** Existing [evaluation](evaluations.md) scenarios were reviewed while the skills were updated. Each was a documentation review comparing the baseline skills with the updated ones, without generated code or runtime checks.
  - "Port GLSL/composer to WebGPU on a pinned older revision", reviewed against a pinned r181 from source only.
  - "Fix development Strict Mode…" and "Fix cropping when a sidebar opens…". Gaps closed: stale Rapier refs and offscreen DPR.
  - "Switch GLBs without leaks…" and "Decoder URL returns HTML under /shop/". Gap closed: r185 decoder hosting.
  - "Shadows pixelate after switching to WebGPURenderer". Five baseline gaps closed.
  - "Physics explodes after tab resume" and "AR placement with emulator but no real device". Gaps closed: gamepad, character controller, Fiber stepping, XR backend and session re-entry.
  - "Switch GLBs without leaks…" for memory evidence, and "Measure a known span in georeferenced BIM". Gaps closed: WebGPU memory counters and tile cache eviction.
  - The upgrade and third-person scenarios above. Gaps closed: the revision checklist and the full character loop.
  - "Fix cropping when a sidebar opens…" as a debugging routing review.

What did not run: browser rendering, any GPU or device (including WebGPU on real hardware and Android), XR headsets, assistive technology, Fiber 10 beta builds, and the other new evaluation rows.

## Full installation from GitHub `main`

Skills CLI 1.10.1 installed all 26 skills from the public default branch (`48bf445`) into a separate fresh temporary project for each agent. The install command was:

```sh
CI=1 npx --yes skills@1.10.1 add cesartevisual/threejs-skills --agent "$agent" --skill '*' --copy -y
```

| Agent | Install directory reported by the CLI | Result |
| --- | --- | --- |
| Claude Code (`claude-code`) | `.claude/skills/` | All 26 skills and bundled references matched |
| Cursor (`cursor`) | `.agents/skills/` | All 26 skills and bundled references matched |
| Codex (`codex`) | `.agents/skills/` | All 26 skills and bundled references matched |

For each agent, `diff -qr` found no differences between the installed skill tree and the local `skills/` source, including bundled references. This verifies file installation, not skill invocation inside each agent.
