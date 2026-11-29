# Inspect TIFXYZ in VC3D

Each valid surface pixel `[row,col]` has three values at that same pixel, `x.tif`, `y.tif` and `z.tif`. Together they locate it in 3D. `meta.json` identifies the coordinate convention. Keep the whole TIFXYZ directory, including the validity information, with the export.

1. Open the same CT acquisition in VC3D and select the matching volume. Import or open the TIFXYZ segment using the segment workflow supported by your VC3D build.
2. Select a valid interior pixel. Read XYZ in the destination voxel frame and inspect that point on the orthogonal CT slices. Repeat far apart, including near a bend. A constant translation suggests an origin mismatch. A displacement that grows with distance suggests a spacing or pyramid-level mismatch.
3. Compare the sampled layer with the adjacent layers and a held-out trace. Record the coordinates and observed deviations. At a gap, distinguish invalid geometry from unavailable CT texture.

The default native saved-run export writes CT voxel coordinates. The explicit original route defaults to physical micrometres unless configured for an output voxel frame. The conversion is `(world_xyz_um − scan_origin_xyz_um) / voxel_um`. Mesh-derived coordinates use float32 with −1 for invalid nodes. The separate UVW exporter uses its own conventions. The [worked example](First-ROI-to-VC3D) includes actual TIFF readback and a slice overlay.


In project-based VC3D builds, select the active volume in the Volume dropdown and the imported surface in the Surface List. Confirm that the Surface view and orthogonal views track the same selection. [VC3D user guide](https://github.com/ScrollPrize/villa/tree/main/volume-cartographer#readme)

**Versioned source** · [FLATTENING.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FLATTENING.md) · [UVW.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/UVW.md)
