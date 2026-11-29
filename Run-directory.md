# Read a run directory

Start at the root passed to `--output`. Read `RUN.json` for the request, source, stage inventory and overall status, then follow the corresponding receipt. For an ordinary workflow:

| Question | Where to look |
| --- | --- |
| Which CT and observations were admitted? | `RUN.json`, `PREPARED.json`, `CALIBRATION.json` |
| Were curves traced or imported? | `FIBRES.json`, `fibres/` |
| Which field bytes and geometry were published? | `FIELD.json`, `field/CHECKPOINT.json` and referenced blocks |
| What was rendered? | `surfaces/` on a native run, or `MESHES.json`, `FLAT.json` and `flat/` on the demo atlas |
| What happened in tile overlaps? | `SEAMS.json` in the separate merge output |

Use `wf status /outputs/175a-roi` for a stage summary. A fresh output from `field-converge` has its own policy and state layout. An export has its own receipt and may use a different root from its source. Preserve those relationships when copying a result. See [resume](Stop-resume-and-extend) and [numerical receipts](Numerical-receipts).

**Versioned source** · [README.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/README.md) · [FORMATS.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FORMATS.md)
