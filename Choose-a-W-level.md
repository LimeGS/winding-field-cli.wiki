# Choose a W level

Start from the region you want to inspect. On a merged scroll, `LEVELS.json` records a common phase and candidate levels. On a saved ordinary run, inspect its calibration, `FIELD.json` geometry and observed support. For a checkpoint and many target levels, the [prepared ranges workflow](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/RANGES.md) can identify chunks whose value ranges might contain a crossing.

`--levels` accepts raw scalar isovalues. For example, if the field declares a `sheet_step` of 2, nominal winding 3 maps to raw level 6. `--level` selects the CT pyramid level. A directory named `level-0000` means the first requested isovalue. Read its receipt to recover the actual number.

Choose one level, extract a small supported region, and locate it on CT before processing neighbours. An empty mesh can be a legitimate result when that value never crosses the supported volume. [Extract a mesh](Extract-a-mesh).

**Versioned source** · [FLATTENING.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FLATTENING.md) · [SCROLL.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SCROLL.md)
