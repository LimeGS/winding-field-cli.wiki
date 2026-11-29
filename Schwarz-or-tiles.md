# Choose between Schwarz and tiles

Choose the route according to the claim you need at the end. If you need a single set of equations to hold across block boundaries, pilot Schwarz against a global reference. If your priority is distributing independent tile jobs and restarting them separately, pilot tiles and test the join. Either choice needs an acceptance threshold and evidence from the intended scan.

| Decision | Two-level Schwarz | Whole-scroll tiles |
| --- | --- | --- |
| How do distant regions communicate? | A coarse correction every sweep, followed by overlapping local solves. | A common coarse prior before fine solves, then an overlap join and blend. |
| Where is work scheduled? | Inside one field workflow. Optional colour batches can run several solves concurrently. | Across separately addressable tile jobs. A merge publishes one checkpoint. |
| What should I inspect? | Cross-block residuals, error against a common reference and sweep history. | Shared-node disagreement, error at seams against the reference, and the merged field on CT. |

### Measured example on PHerc0175A

Both routes used the same frozen 32³ level-0 observations at 8.64 µm, 26 curves, 269 global pair rows and a common 34.56 µm prior. The reference was independently assembled from the sampled observations and solved in FP64 with SciPy. Its relative residual was 9.9 × 10⁻¹². All runs covered the same 17,880 supported nodes. The ROI was ZYX `[1503:1535, 4038:4070, 6062:6094]`.

| CPU route | Solve + join (s) | Parent peak RSS (MiB) | Raw max error (turns) | Interface p95 error (turns) | Relative residual | Pass |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Schwarz, 1 sweep | 2.06 | 250 | 0.0679 | 0.0214 | 0.417 | No |
| Schwarz, 4 sweeps | 2.27 | 232 | 0.000365 | 0.000356 | 0.0000767 | Yes |
| Schwarz, 8 sweeps | 3.21 | 234 | 0.00000451 | 0.00000432 | 0.00000177 | Yes |
| Two tiles, 1 sweep each + overlap merge | 2.43 | 234 | 0.0127 | 0.0109 | 0.0243 | No |

The acceptance test required ≥99% coverage, maximum raw error and absolute anchor error each ≤0.01 turns, and unshifted free-node relative residual ≤0.01. Interface p95 measures deviation from the reference at supported nodes on either side of the common cut (local x=15,16). Tile-to-tile seam p95 was 0.015 turns. It answers a different question from error against the reference.

Schwarz used block edge 16, halo 2, coarse factor 4. The manually staged tiles used six nodes of overlap per side. Local tolerance was 10⁻⁷ with a 12,000-iteration cap. Time covers the field calls plus the tile merge where applicable (2.18 s for merge alone). It excludes input preparation, the shared prior, scoring and independent reference solve. Memory is the parent process RSS sampled every 5 ms during these calls in one macOS arm64 process. Children and GPU allocations are excluded. Each budget was timed once.

Four sweeps were the smallest **tested** Schwarz budget that met the thresholds. The timing does not establish whole-scroll throughput or a production-GPU winner. For a production decision, repeat both routes at the same acceptance target on your hardware, include merge and checkpoint I/O, and measure peak VRAM and total process-tree memory. Check a held-out physical trace as well.

[Measurement receipt](https://raw.githubusercontent.com/wiki/LimeGS/winding-field-cli/measurements/pherc0175a-routes.json) · [Comparison driver](https://github.com/LimeGS/winding-field/blob/0649193e3ca28354eab37335196d104a983bf1f7/benchmarks/winding/compare_schwarz_tiles.py) · [Run Schwarz](Experimental-Schwarz) · [Run tiles](Whole-scroll-tiles)

**Versioned source** · [SCROLL.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SCROLL.md) · [SOLVER-PERFORMANCE.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SOLVER-PERFORMANCE.md)
