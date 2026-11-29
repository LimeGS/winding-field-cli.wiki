# Stop, resume or extend a run

For an ordinary workflow, request a cooperative stop with Ctrl-C or create a marker from another shell. Wait for the writer to exit before starting the next command.

```sh
touch outputs/175a-roi/STOP
wf status /outputs/175a-roi
wf field /outputs/175a-roi
```

`field` continues through the field stage. `wf resume /outputs/175a-roi` continues through the saved terminal workflow. Both clear the ordinary run’s stop marker and validate the saved work. Keep the input files, receipts and run location consistent. A changed scientific request needs a fresh output.

| Situation | Action |
| --- | --- |
| Ordinary field exhausted four sweeps and has no downstream surfaces | `wf resume /outputs/175a-roi --field-sweeps 8` sets eight **total**, adding up to four. |
| Native surfaces need more time | `wf resume /outputs/175a-roi --extra-surface-seconds 600`. Check already published partial levels separately. |
| Tile driver interrupted | Rerun `wf scroll tiles /outputs/plan --jobs 1` on the same plan. |
| Automatic field paused | Remove its `STOP` marker if present, then `wf field-converge /outputs/auto --resume`. |
| Automatic field reached its sweep limit | Start a new generation with a larger absolute total via `wf field-converge /outputs/auto --output /outputs/auto-next --max-sweeps 64`. |

If the runtime refuses a checkpoint, retain it and read the compatibility error. Editing a receipt would destroy the evidence needed to decide whether the old bytes can be reused.

**Versioned source** · [README.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/README.md) · [FIELD-CONVERGENCE.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FIELD-CONVERGENCE.md) · [SCROLL.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SCROLL.md)
