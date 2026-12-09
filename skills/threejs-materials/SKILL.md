---
name: threejs-materials
description: "Implement Three.js PBR materials, texture mapping, transparency, and color-management fixes."
---

# Materials and Textures

Choose unlit, standard PBR or physical layers based on the surface. Check a neutral material under reference lighting before tuning product color. Account for the rendering cost of transmission and other physical layers.

- **Wrong colors or maps.** Set color space by texture meaning. Base color and emissive carry color. Normals, roughness, metalness and AO carry data. Preserve valid glTF settings and verify UV channels, wrapping, orientation and samplers. Trace tone mapping and postprocessing so display conversion happens once.
- **Coverage and sorting.** Choose opaque, alpha test, supported hashed coverage or blending. Check representative overlaps, depth writes, facing and shadows. Draw ordering alone cannot fix intersecting blended surfaces.
- **Variants.** Clone materials only where independent edits are needed. Keep immutable textures shared and dispose materials and textures according to their separate ownership. Distinguish value changes from shader-feature changes that require `needsUpdate`.

Check the installed revision and renderer before applying migration notes or changing materials.

- **Model turns black after an upgrade.** Check the environment, direct lights and texture color spaces before editing materials. In r181, rough materials became brighter and indirect specular changed. r186 improved PBR energy conservation again. Compare with a same-revision reference under matched lighting before retuning assets.
- **Color management.** r177 renamed `fromWorkingColorSpace()` to `workingToColorSpace()` and `toWorkingColorSpace()` to `colorSpaceToWorking()`. r187 removed the old aliases. Verify the installed `ColorManagement`, renderer and browser output before promising Display P3 or HDR. [Wide-gamut roadmap](https://github.com/mrdoob/three.js/issues/26479)
- **Material APIs.** From r178, `MultiplyBlending` and `SubtractiveBlending` require `premultipliedAlpha = true`. r187 deprecated `iridescenceThicknessRange` in favor of `iridescenceThicknessMinimum` and `iridescenceThicknessMaximum`. On WebGPURenderer, use node materials for custom slots and consult threejs-webgpu.

Verify the requested change in neutral and final lighting, at oblique angles or intended mobile resolution as applicable.

[Material API](https://threejs.org/docs/pages/Material.html.md) · [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) · [r186 notes](https://github.com/mrdoob/three.js/releases/tag/r186) · [r187 notes](https://github.com/mrdoob/three.js/releases/tag/r187)
