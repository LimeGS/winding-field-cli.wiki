# Experimental two-level Schwarz

A sweep starts with a global correction on a coarser grid, then solves overlapping fine blocks. Each block reads its halo but writes only its owned core. The coarse correction carries long-wavelength errors between distant blocks. It belongs to this field solve and is recomputed across sweeps. The completed coarse field consumed by the tiles workflow is a different artifact.

On a new ordinary multi-block run, add `--field-coarse-factor 4 --field-pair-scope global` to a supported `wf run` recipe. Factor 4 is an example. The default factor is 0 (off). With the factor enabled the CLI defaults to global pairs, a block edge of 128 and halo 8 at the documented revision. A tiny ROI fitting in one block is unsuitable for assessing multi-block speedups.

Global pairs are sampled once across the field. A pair crossing a block boundary still contributes to the equations inside the block. Rebuilding pairs independently in each crop changes those equations. Wider halos increase work per block. Eight-colour scheduling permits simultaneous local solves against a common pre-batch field and may change the number of sweeps needed.

Compare saved values, the global residual, boundary errors, wall time and peak memory on the same observations and stopping goal. See [Schwarz or tiles](Schwarz-or-tiles) for measured results and [Lean formalization](Lean-formalization) for the modeled residual and energy properties.

**Versioned source** · [cli.py](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/src/winding_field/cli.py) · [SOLVER-PERFORMANCE.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SOLVER-PERFORMANCE.md) · [core.json](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/provenance/core.json)
