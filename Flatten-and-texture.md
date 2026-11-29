# Flatten a sheet and sample CT

A mesh contains 3D geometry. Flattening assigns positions in a 2D image to that geometry. Rendering then samples the registered CT at the mapped positions. A large image can contain holes, multiple pieces or oversampling. Keep the validity masks and component receipts beside the image.

```sh
wf export-sheets --run /outputs/175a-roi --levels -31 \
  --output /outputs/exports/W-31
```

Replace −31 with a level crossing your field. On Linux x86-64 the default native sheet route uses a sheet-wide map per piece with Flatboi SLIM and a chart fallback when needed. Inspect `SHEETS.json`, the individual `LEVEL.json`, component overviews, PNG tiles and TIFXYZ. Rerun the same export with `--resume` after an interruption.

The explicit `original` method uses global LSCM and writes a different directory layout and coordinate convention. The [first ROI tutorial](First-ROI-to-VC3D) demonstrates that path with a destination voxel frame. For a mesh from the scroll planner, use the `scroll render-ct` command in [whole-scroll tiles](Whole-scroll-tiles) to select the texture sampling pitch independently.

**Versioned source** · [FLATTENING.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FLATTENING.md) · [PATCHES.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/PATCHES.md) · [CONSTANT-SHEET.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/CONSTANT-SHEET.md)
