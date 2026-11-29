# Glossary

| Term | Meaning in this CLI |
| --- | --- |
| Acquisition / frame | Which scan and coordinate system the data belong to. |
| Anchor / gauge | A prescribed field value that fixes a reference, including an otherwise free additive offset. |
| Core / halo | Nodes a block owns and writes / neighbouring nodes supplying context for its solve. |
| Coarse prior | A completed lower-resolution field used to initialize or guide another solve. |
| Coarse correction | A lower-dimensional update computed during a two-level Schwarz sweep. |
| Residual | Discrepancy in the numerical equations for a candidate field. A global stopping decision also specifies normalization and tolerance. |
| Support | Where a product has observations or valid data under the selected policy. |
| Sweep | One traversal of the scheduled blocks. A block can run many iterative solver steps within a sweep. |
| Tile / seam | An independently processed region / the overlap where estimates from neighbouring tiles can be compared. |
| Raw level / sheet step | Isovalue used by extraction / scale between nominal W and raw field values. |
| TIFXYZ | X, Y and Z TIFF planes mapping a surface raster back into a 3D frame. |
| Receipt | A machine-readable record of a stage, its inputs, output or checks. Read its named status to interpret it. |

**Versioned source** · [FORMATS.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FORMATS.md) · [FIELD-CONVERGENCE.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FIELD-CONVERGENCE.md) · [SCROLL.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SCROLL.md)
