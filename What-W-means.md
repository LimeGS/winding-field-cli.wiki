# What a winding field means

Imagine walking across successive wraps of a scroll. A useful winding coordinate changes as you cross layers and stays nearly constant as you move along a sheet. The solver fits one scalar value per field node to measurements, including local orientation, spacing and constraints along fibres. Fixing a reference value anchors its otherwise ambiguous offset.

A surface extracted at a constant field value is a candidate sheet. In a poorly observed region a smooth numerical field can connect different physical sheets. A stored number also needs a calibration before it can be interpreted as a winding label. For a nominal winding coordinate `W`, the export level is `W × sheet_step` in raw field units.

Three questions lead to different checks. Use [convergence](Field-convergence) to ask how well the saved numbers satisfy the equations, [choose a level](Choose-a-W-level) to locate the surface to export, and [physical validation](Physical-sheet-validation) to ask whether that surface follows the intended papyrus.

**Versioned source** · [README.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/README.md) · [FORMATS.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FORMATS.md) · [FLATTENING.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FLATTENING.md)
