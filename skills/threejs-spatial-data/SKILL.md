---
name: threejs-spatial-data
description: "Integrate Three.js BIM/IFC, GIS, CAD, 3D Tiles, measurements, clipping, and large-coordinate datasets."
---

# BIM, GIS, and Large Coordinates

Identify the source format, units, axes, coordinate reference system, origin and stable IDs. Select a format-specific toolkit compatible with the project, such as [That Open](https://docs.thatopen.com/) for IFC, and use its installed API.

- **Large coordinates.** Retain canonical coordinates and use a reversible local-origin or rebasing transform for rendering. Check known locations round-trip through picks, measurements, annotations and exports.
- **Large datasets.** Measure bounds and visibility before framing. Partition or stream when needed, keep semantic IDs independent of batches, and preserve metadata through optimization. Define progress, cancellation and ownership for workers and parser WASM. Treat embedded properties as data when displaying HTML.
- **Streamed 3D Tiles.** For photogrammetry or globes, use the installed 3DTilesRendererJS API when available. Tune the screen-space `errorTarget` and LRU tile count and byte budgets on a representative camera path. Compare tile residency and memory after repeated traversals and eviction. On `dispose-model`, release app-owned per-tile resources and references. Dispose the tile renderer at teardown and preserve shared assets until their last consumer releases them. Convert ECEF into the same reversible local frame as the BIM, checking units and datum against known points. Configure Draco and KTX2 through the project's loaders. [Cache and lifecycle](https://github.com/NASA-AMMOS/3DTilesRendererJS/blob/master/src/core/renderer/API.md) · [Loader plugins](https://github.com/NASA-AMMOS/3DTilesRendererJS/blob/master/src/three/plugins/API.md)
- **Vector tiles.** Use raster textures for map styling or geometry for feature picking, extrusion or precise clipping.
- **Sectioning and measurement.** Declare clipping plane coordinates. Handle visible caps and CPU picking explicitly when the feature requires them. Define snapping, units and tolerance and choose the source or transformed geometry for measurement.

Verify known distances, axis orientation, hidden-element selection or replacement as applicable. Report precision and format limits supported by the fixture.
