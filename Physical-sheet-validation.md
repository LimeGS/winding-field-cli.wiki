# Can I trust this sheet?

A field that optimizes its equations can still follow the wrong wrap. For example, a misregistered fibre may consistently constrain the adjacent layer. A small residual measures fidelity to those supplied equations. Determining sheet identity requires evidence tied independently to the CT.

### Inspect one candidate

1. Record scan ID, CT level, frame, ROI, raw isovalue, sheet step and output frame. Pick held-out traces or annotated surface points that were excluded from the inputs.
2. Overlay the candidate on orthogonal slices at several points along the same sheet. Include bends, close neighbours, crossings of solver or tile boundaries, and gaps. Record unsupported or ambiguous positions as unscorable.
3. Measure distance to the intended surface in voxels and µm. Compare with local inter-sheet spacing. Track adjacent-wrap switches separately from distance. A small average can conceal a long wrong-wrap segment.
4. Report the number of scorable samples, their spatial coverage, the worst regions and disagreements between reviewers. Save slice coordinates and overlays so another reader can inspect the same locations.

### Report a decision

A useful report might say “the numerical criterion passed on this checkpoint; 84 of 100 held-out locations could be scored; two of the 84 followed an adjacent wrap.” Those numbers illustrate the reporting format. Keep the unscorable regions visible when deciding where the sheet can be used.

The [first ROI overlay](First-ROI-to-VC3D) shows why registration and identity need separate checks. At native z=12 the green level runs between the bright ridges of the synthetic layers. Its TIFF coordinates passed readback; labeling the curve as a bright ridge would require different evidence. The [Lean page](Lean-formalization) explains which mathematical claims can be replayed independently.

**Versioned source** · [SCROLL.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SCROLL.md) · [FIELD-CONVERGENCE.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FIELD-CONVERGENCE.md) · [FLATTENING.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FLATTENING.md)
