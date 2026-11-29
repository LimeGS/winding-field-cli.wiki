# Choose CT and crop an ROI

Choose an exact scan and CT pyramid level. A scroll may have several acquisitions with different geometry. A local 3D Zarr v2 or a supported remote source works. Use the physical voxel size from acquisition metadata where units are missing. An omitted ROI selects the entire chosen level, which can change the storage estimate by orders of magnitude.

```sh
CT='s3://vesuvius-challenge-open-data/PHerc0175A/volumes/20250521115057-8.640um-1.2m-116keV-masked.zarr'
wf plan --source "$CT" --voxel-um 8.64 \
  --roi 1488 1536 4032 4080 6048 6096 \
  --field-spacing-um 17 --device cpu --ct-mode stream \
  --until field --output /outputs/175a-roi
```

This box contains 48 × 48 × 48 level-0 CT voxels. Review the planned observation and field grids, temporary storage, host RAM and disk reserve. If they fit, replace `plan` with `run` in the same command. Inference may read context outside the ROI. Keep the source identity, ROI and level with any mesh exported from the run. See [coordinates and sampling](Coordinates-and-sampling).

**Versioned source** · [README.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/README.md) · [STREAMING.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/STREAMING.md)
