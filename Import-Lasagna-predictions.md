# Import Lasagna predictions

Use `--lasagna-input /data/lasagna/input.lasagna.json` on a new CT run to reuse surface predictions. Keep the manifest together with its referenced scalar Zarr v2 channels `cos`, `grad_mag`, `nx` and `ny`. Mount the full directory. The paths inside the manifest must resolve from the CLI environment.

Check registration against the acquisition, physical origin, spacing and requested ROI. Supply `--lasagna-geometry` for an uncalibrated base grid. Check the calibration receipt and the coverage of supported voxels after preparation. Qual still supplies fibres unless an AFV is provided.

For the whole-scroll counted-density workflow, use the generated manifest consistently for coarse and fine stages so both use the same density calibration. Retain its inputs and settings with the plan. See [whole-scroll tiles](Whole-scroll-tiles).

**Versioned source** · [LASAGNA.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/LASAGNA.md) · [LASAGNA-CALIBRATED.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/LASAGNA-CALIBRATED.md)
