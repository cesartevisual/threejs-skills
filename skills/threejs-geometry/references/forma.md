# Author a static GLB with Forma

Use the project's existing loader and asset directory. For a supplied GLB, start at the loader checks below. If Forma is unavailable, author and export through the project's existing modeling pipeline or assemble simple shapes with Three.js primitives. Keep the part names and unit contract either way.

## Model the bench stop

Save this as `bench-stop.forma`. The mount plate has a through-hole for a fastener. The offset stop block sits on top and remains separately selectable.

```forma
units("mm")
_bore = cyl(8, 14, at=(-37, 10, 4))
mount_plate = box(120, 72, 8, z0=0)
  | cut(_bore)
  | mat("graphite", color=(0.16, 0.19, 0.22), roughness=0.65)
stop_block = box(32, 40, 22, at=(34, 0, 19))
  | mat("amber", color=(0.82, 0.33, 0.06), roughness=0.48)
```

Run the configured or cached `forma-3d` executable. Substitute its path if it is outside `PATH`, or use `forma` for an equivalent native CLI. Example checked with 0.4.5.

```sh
forma-3d eval --strict --scene --out bench-stop.glb < bench-stop.forma
```

Include `--scene` to export all named parts. The underscore keeps the cutter local. Add `--render bench-stop.png` to the same call if a studio preview helps check the composition. With Forma MCP already connected, send the code to `eval` with `strict: true`, `scene: true`, and `out: ["bench-stop.glb"]`. Append the PNG path to that list for a preview. Use a clean scene for this example. See the [v0.4.5 Forma skill](https://github.com/wrong-nebula/forma/blob/v0.4.5/SKILL.md) for syntax and tool arguments.

## Check the export and load it

- Check the strict report for two watertight parts (`WT=ok`, `NM=0`, `B=0`). The plate measures 120 × 72 × 8 mm with genus 1. The block measures 32 × 40 × 22 mm with genus 0 and starts at Z = 8 mm.
- Load the export through the project's glTF loader. Inspect the mesh nodes and confirm the `mount_plate` → `graphite` and `stop_block` → `amber` material bindings. Measure the assembly with its loaded world transforms. Forma's Z-up millimetres convert to Y-up metres as `(x, z, -y) × 0.001`. Expect XYZ extents of 0.120 × 0.030 × 0.072 m, a base at Y = 0, and the hole centered at X = −0.037 m, Z = −0.010 m.
- Place the asset using the project's path, scale and origin conventions. Check the upright pose, hole visibility and independent part selection in the running viewer. Treat a studio preview as a check of the authored shape. The viewer also exercises loader behavior, materials, lighting and interaction.
