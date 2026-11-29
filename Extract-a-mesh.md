# Extract a mesh

For a merged scroll, the merge publishes a request containing the checkpoint, geometry and selected levels. Use it directly.

```sh
wf prepared mesh --config /outputs/merged/surface-run.json \
  --output /outputs/meshes --parallel-levels
```

Check the per-level products against their recorded scalar levels. With parallel levels each bundle is independent, and `LEVELS.json` indexes the output. Meshing walks the field grid. Adding level workers can improve throughput while multiplying concurrent reads, temporary storage and memory use. For many sparsely occupied levels, generate the field’s range index once and pass its file using `--tile-ranges`.

For an ordinary CLI run, `wf export-sheets --run ... --levels ...` includes extraction and flattening. An external field needs a [prepared descriptor](External-fields). Before texturing, inspect the mesh extent and components against observed support. Tiny islands and cuts can materially change downstream coverage. Continue with [flatten and texture](Flatten-and-texture).

**Versioned source** · [PREPARED.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/PREPARED.md) · [RANGES.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/RANGES.md) · [SURFACE_TOOLS.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/SURFACE_TOOLS.md)
