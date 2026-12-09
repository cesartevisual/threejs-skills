---
name: threejs-geometry
description: "Choose Three.js primitives, BufferGeometry, InstancedMesh or BatchedMesh, and author dimensioned static GLB meshes with Forma."
---

# Geometry and Instancing

Use built-in geometry for simple shapes, BufferGeometry for custom topology or runtime edits, and instancing for repeated geometry/material pairs. For authored dimensioned solids, boolean cuts or multipart models, use the [Forma authoring guide](references/forma.md). Load supplied meshes through the project's asset pipeline.

- **Custom topology.** Choose indexed or non-indexed data deliberately. Match attribute counts and triangle winding. Duplicate vertices where UV seams or hard normals require it. Tie tessellation to silhouette and deformation. Recomputing normals leaves UVs and tangents as separate work.
- **Dynamic data.** Allocate capacity and set usage before first render. Write typed arrays, set `needsUpdate`, and use supported update ranges. Refresh bounds when edits affect culling or picking. Use a collision representation suited to the shape.
- **Instances.** Use `InstancedMesh` for one geometry/material pair. Culling and sorting operate on the mesh as a whole. Map pick `instanceId` to a stable application ID and verify the intersection field in the installed revision. Flag matrix and color writes, refresh bounds after transforms, and split spatially when a single bound prevents effective culling. Highlight through instance data where possible.

- **Batches.** Use `BatchedMesh` for multiple geometries with matching attribute layouts and one shared material. Reserve vertex, index and instance capacity. Register each geometry with `addGeometry`, then create placements with `addInstance`. Tune `perObjectFrustumCulled` and `sortObjects`, use `setVisibleAt` and `setColorAt` for individual placements, and call `optimize()` to reclaim gaps after removals. Verify the pick field (`batchId` in r187). r187 fixes sort corruption, draw ranges and leaks. [BatchedMesh](https://threejs.org/docs/pages/BatchedMesh.html.md) · [r187](https://github.com/mrdoob/three.js/releases/tag/r187)
- **Revision checks.** Match the installed source. `CapsuleGeometry` renamed `length` to `height` in r176. r185 fixed `computeVertexNormals()` attribute counts. Since r186, clone before `toTrianglesDrawMode()` if you need the original index, and await meshoptimizer-based `SimplifyModifier.modify()`. [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) · [r185](https://github.com/mrdoob/three.js/releases/tag/r185)

Share immutable geometry and dispose it after its last consumer. Check winding and normals under directional light, seams with a checker texture, and culling and picking after updates. Match the [InstancedMesh API](https://threejs.org/docs/pages/InstancedMesh.html.md) to the installed Three.js revision.
