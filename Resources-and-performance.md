# Size CPU, GPU, RAM, disk and workers

Measure each stage separately. The GPU solving the field, the CPU importing fibres and the disk publishing meshes can have different bottlenecks in the same run.

| Stage | Quantity to budget | Useful first measurement |
| --- | --- | --- |
| Preparation and AFV import | Observation grid, context reads, curves intersecting support, workers | Elapsed time, blocks scanned, curves kept, scratch and disk throughput |
| One-block coarse solve | Grid dimensions, precision and fibre rows | Peak device allocation and solver iterations |
| Schwarz fine sweep | Block edge plus halo, global coarse system, number of local workers | Time and peak memory to reach the same stored-field error |
| Independent tiles | Simultaneous tiles per device and per host | Slowest tile, per-device peak, host RSS and merge time |
| Mesh and render | Number of levels, faces, output pitch, texture canvas | Peak scratch per level and valid textured area |

The CLI’s PHerc0175A coarse example estimates roughly 121 bytes per node plus 419 bytes per fibre constraint row for its FP64 configuration. Treat this as a starting estimate for that implementation. Measure an actual pilot on the target GPU before increasing concurrency. Record GPU model, precision, software revision, host RAM, peak VRAM, cold/warm cache state and validation target with each timing. A GTX 1660 smoke test establishes feasibility only for the tested workload.

For whole-scroll jobs run `wf plan` and `wf scroll plan` at their respective stages. Coarsening only the solver leaves CT preparation and intermediate products to budget. See [Schwarz or tiles](Schwarz-or-tiles) for a matched comparison.

**Versioned source** · [SCROLL.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SCROLL.md) · [SOLVER-PERFORMANCE.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SOLVER-PERFORMANCE.md) · [AFV-IMPORT.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/AFV-IMPORT.md)
