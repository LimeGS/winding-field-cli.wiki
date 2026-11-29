# Read numerical receipts

| Evidence | Question it answers | What else to inspect |
| --- | --- | --- |
| `FIELD_READY` and a checkpoint digest | Which field was published? | Geometry, support, numerical status and `global_converged` |
| Local solve convergence | Did each conditional block meet its solver tolerance? | Global residual on the saved field |
| `VERIFIED_CONVERGED` | Did the saved field meet this generation’s residual and gauge policy? | Operator identity, tolerance, denominator and support |
| `SEAMS.json` | How far did overlapping tile estimates disagree? | Coverage and CT at the worst seams |
| A Lean certificate | Did the saved values satisfy the property in this hash-bound independent request? | The problem specification and link to the original measurements |
| TIFXYZ readback | Can the published coordinate arrays be read with the reported numerical properties? | Destination frame, actual viewer and CT registration |

For example, the [first ROI](First-ROI-to-VC3D) produced a usable checkpoint and a readable TIFXYZ despite `global_converged: false`. Report each conclusion alongside the artifact it describes. For a published claim, retain the immutable field bytes, request and input hashes, accepted tolerance and coverage. See [Lean formalization](Lean-formalization) for the exact arithmetic checks.

**Versioned source** · [FIELD-CONVERGENCE.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FIELD-CONVERGENCE.md) · [FIELD-ADVICE.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FIELD-ADVICE.md) · [SCROLL.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SCROLL.md)
