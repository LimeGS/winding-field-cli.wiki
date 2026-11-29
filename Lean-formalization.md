# What does Lean verify about a winding field?

A winding field assigns a number to each point in the scan. The solver chooses those numbers to fit observations about the papyrus. Lean can check a precise claim about the result. For example, given the specified anchors and fibre observations, does the **field actually saved to disk** minimize the declared numerical error?

Consider two nodes. An independent measurement fixes the first at 0 and requires the second to be one turn higher. The saved field `[0, 1]` satisfies both conditions. The field `[100, 101]` has exactly the right difference but violates the anchor. An exact-minimum certificate rejects it. If the specification contains only the difference, both fields minimize the error. The choice of anchor determines what you can claim about the absolute level.

## Why solving in blocks can give the same equations

Schwarz solves overlapping blocks, then writes each block’s core. A fibre can start inside one block and end outside it. Dropping the other endpoint changes the equation at the inside node.

| Contract | What Lean proves under the model’s assumptions |
| --- | --- |
| Anchors and residuals | For the same field, a free node has the same residual in its owning block and in the whole grid. An exterior anchor contributes its prescribed value. A pending coarse correction applies only to free nodes awaiting their write. The reference residual used for normalization is independent of the partition and sweep state. |
| Coarse correction | For independent observation rows, assembling the masked Galerkin operator over owners gives the same matrix as projecting the global equations when each fine node has exactly one owner. |
| Fibre consensus | When observations share a weighted mean, retaining the exterior contributions gives the same equations at the owned nodes as using the complete group. |
| Energy of a write | Under the proved step conditions, the correction applied to the owned nodes cannot increase the modeled energy. Simultaneous updates have an additional coupling term. Disjoint cores alone do not guarantee a decrease. |

These are general theorems. Separate bridge tests compare the Lean calculations with actual core outputs on selected fixtures. [Theorems, assumptions and bridge tests](https://github.com/LimeGS/winding-field/tree/f90adcbb0f30ce3150bf95609da1ee6c9f98d9ff/lean-verification)

## What a certificate says about one output

For an exact quadratic check, the verifier takes the saved field, an independently specified problem, and a request identifying that problem by hash. It decodes FP32 or FP64 values from their bits, including subnormal values. Each hard anchor must match exactly. At every free node, the weighted equation residual must be zero. Individual observations may disagree with one another even at the minimum. Lean proves that no feasible rational field has a lower value of the declared quadratic objective.

For independent rows, the verifier can split that check among owners. Each owner checks its nodes against the same saved values and global rows, including rows crossing a boundary. A final Lean proof checks that the owners cover every node exactly once and composes their results. An omitted owner, an overlap, or an incorrect anchor prevents certification. Lean currently loads the shared sparse model and visits its rows once per owner, so partitioning does not place a fixed memory bound on the whole proof.

Other requests answer different questions. Quadratic checks can bound field error against a certified reference under the selected conditions. Robust objectives support bounds on excess energy. Arrival fields support error bounds for the declared rays when the required witnesses exist. A solver’s convergence receipt and a formal certificate report different properties. [Coverage by objective and saved format](https://github.com/LimeGS/winding-field/blob/f90adcbb0f30ce3150bf95609da1ee6c9f98d9ff/lean-verification/COVERAGE.md)

## How to check a field

Use a separate Python 3.11 or 3.12 environment for the verifier. This keeps the CLI’s pinned numerical runtime intact. Install [Elan](https://github.com/leanprover/elan) and make its `lake` command available on your PATH. Elan selects the version of Lean specified by the core.

```sh
python -m pip install "git+https://github.com/LimeGS/winding-field.git@f90adcbb0f30ce3150bf95609da1ee6c9f98d9ff"
python -m field_certification problem.json field.npy --request request.json
```

Prepare the problem from the input measurements, independently of the candidate. The versioned request names the property and pins the SHA-256 of the problem. Exit code 0 and a JSON receipt with `certified: true` mean that the requested property passed. To publish a replayable ZIP, also pass `--request-sha256` with the independently trusted request digest and `--publish result.zip`. A complete supported CLI field directory can replace the NPY when the specification supplies the required geometry. [Runnable two-node example, request schema and checkpoint instructions](https://github.com/LimeGS/winding-field/blob/f90adcbb0f30ce3150bf95609da1ee6c9f98d9ff/lean-verification/README.md#certify-a-saved-field-against-independent-observations)

## What CI and physical validation establish

The core’s required `proofs-and-bridges` job compiles the Lean project, audits theorem axioms, exercises the Python bridges, and verifies accepted and rejected fields from installed packages. A green job checks the revision and its fixtures. Certify a production field separately to obtain a receipt for its actual bytes and requested property. [Core CI workflow](https://github.com/LimeGS/winding-field/blob/f90adcbb0f30ce3150bf95609da1ee6c9f98d9ff/.github/workflows/lean-pilot.yml)

The proofs assume the declared equations describe the intended experiment. File decoding and translation into the Lean model remain part of the trusted software. A wrong CT registration or a fibre assigned to the adjacent sheet can yield a mathematically optimal field for the wrong observations. Identifying the physical sheet still requires independent CT evidence, annotated surfaces or held-out traces.
