# Whole-scroll tiles and merge

Use this route when you can solve a coarse field for the scan and distribute fine ROIs separately. All tiles need the same acquisition, CT level, fine grid and calibrated observations. The coarse prior is a completed field of its own. Check the field grid and budget before launching it.

### 1. Establish the coarse reference

This PHerc0175A recipe uses registered AFV and Lasagna inputs already present under `data/`. The CT URL and example dimensions are acquisition-specific.

```sh
CT='s3://vesuvius-challenge-open-data/PHerc0175A/volumes/20250521115057-8.640um-1.2m-116keV-masked.zarr'
wf run --source "$CT" --voxel-um 8.64 --level 2 --stride 4 --field-spacing-um 138.24 \
  --fibres /data/scroll.afv --lasagna-input /data/lasagna/input.lasagna.json \
  --field-chunk 640 --sweeps 1 --rtol 1e-7 --maxiter 50000 --until field \
  --output /outputs/coarse
```

Here 640 covers the 625-node longest coarse dimension. That selects one global block; each sweep still has an iterative linear solve. A smaller chunk can split another scan’s coarse solve into blocks. Check convergence and resources for the actual dimensions. This setting is distinct from [Schwarz’s coarse correction](Experimental-Schwarz).

### 2. Plan, solve and merge fine tiles

```sh
wf scroll plan --source "$CT" --voxel-um 8.64 --level 2 --field-spacing-um 34.56 \
  --coarse /outputs/coarse --fibres /data/scroll.afv \
  --lasagna-input /data/lasagna/input.lasagna.json \
  --gpu-memory-gib 80 --output /outputs/plan
wf scroll tiles /outputs/plan --jobs 1
wf scroll merge /outputs/plan --output /outputs/merged --workers 1
```

Replace 80 with the planning budget for the target GPU. Start with one job to measure actual peak use, then scale jobs to the host and GPUs. Inspect per-tile logs and statuses. Running the same tile command again continues the plan. The overlap join fits offsets and tilts from neighbouring solutions and blends shared regions.

### 3. Decide whether to extract surfaces

Inspect `SEAMS.json` for median, p95 and half-winding disagreement, `FIELD.json` for the join and global status, and `LEVELS.json` for the common level calibration. A completed merge can still have unacceptable joins. Inspect the largest seams against CT before committing to a whole-scroll export.

```sh
wf prepared mesh --config /outputs/merged/surface-run.json \
  --output /outputs/meshes --parallel-levels
wf scroll render-ct --mesh /outputs/meshes/level-0000 --source "$CT" \
  --voxel-um 8.64 --level 0 --render-pitch-um 8.64 \
  --output /outputs/render/level-0000
```

The last command samples the original-resolution CT for one mesh extracted on the coarser field grid. Record both pitches.

**Versioned source** · [SCROLL.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SCROLL.md) · [README.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/tools/scroll/README.md)
