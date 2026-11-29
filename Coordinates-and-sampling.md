# Coordinates, grids and strides

| Quantity | Convention |
| --- | --- |
| Array indices and ROI arguments | ZYX. Each low bound is inclusive and each high bound exclusive. |
| World positions, origins and spacings | XYZ. Apply the descriptor’s unit scale before comparing physical positions. |
| CT level and observation stride | Select sampled CT data and spacing. Inspect actual metadata for that level. |
| Fibre sampling and field pitch | Tracing or pair density and solver-node spacing control different work. Read the actual grid in `FIELD.json`. |
| Flattening/render pitch | Controls sampling of the surface output. It cannot restore resolution lost in the input or field. |

**Worked example.** A scan has world origin XYZ `[20,40,80]` µm and isotropic 4 µm voxels. A crop starts at ZYX `[2,2,4]`, so its first node is native XYZ voxel `[4,2,2]`, local ZYX `[0,0,0]`, and world XYZ `[36,48,88]` µm. To export that point to the parent scan, subtract the scan origin and divide by 4. This is the geometry of the [first ROI](First-ROI-to-VC3D).

On the documented learned Qual path, observations must be isotropic uint8 at 8.64–9.6 µm. The 4 µm demo uses classical predictions. For a coarser output grid on real CT, change field spacing independently and verify the resulting shape and pitch.

**Versioned source** · [README.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/README.md) · [FORMATS.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FORMATS.md) · [FLATTENING.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FLATTENING.md)
