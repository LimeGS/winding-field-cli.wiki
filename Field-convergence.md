# Field convergence and stopping

`--rtol` governs a local linear solve. A small change between sweeps measures movement. To test the saved field against the global equations, use the opt-in automatic workflow. Prepare a fresh workflow with `--until fibres` and choose this route before creating its field. The source needs completed prepared/fibre receipts and no existing legacy field.

```sh
wf field-converge /outputs/inputs --output /outputs/auto \
  --max-sweeps 32 --global-rtol 1e-6
```

It copies the required inputs into a separate generation and uses a global fibre-pair catalogue. On free nodes it evaluates the norm of the stored-field residual against a fixed reference norm after accounting for the prescribed anchor. Acceptance requires the residual to be at most the declared relative tolerance times that reference, **and** the codec gauge check to pass. If the reference norm is zero, the residual must be zero.

Read `convergence/STATE.json` for the measured numerator, denominator, policy and reason. `VERIFIED_CONVERGED` passes this test. `SWEEP_LIMIT` exhausts the budget and `STAGNATED` records insufficient improvement. A tolerance pass still allows numerical error. For a stronger property about particular bytes, see [Lean formalization](Lean-formalization). For a physical identification, see [sheet validation](Physical-sheet-validation).

**Versioned source** · [FIELD-CONVERGENCE.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FIELD-CONVERGENCE.md) · [FIELD-ADVICE.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FIELD-ADVICE.md)
