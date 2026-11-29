# Start from an external field

A prepared surface request lets you go directly from a fitted scalar field to geometry. Begin with the versioned example below. Set its field path and SHA-256, support mask when available, frame, shape, origin, spacing, unit scale, sheet step and desired levels. Relative paths resolve beside the JSON.

```sh
wf prepared surfaces --config /data/surface-run.json --output /outputs/external-surfaces
```

A dense NPY is ordered ZYX. For a CLI checkpoint, use `kind: chunks`, point to the immutable `field/CHECKPOINT.json`, preserve the referenced chunks and copy the geometry from the matching `FIELD.json`. Use observed support when extracting surfaces from measured regions. For remote fields the prepared guide also documents the Zarr v2 descriptor and integrity checks.

Inspect the OBJ and geometry views. CT texturing needs the corresponding registered CT. Follow [flatten and texture](Flatten-and-texture) once that source is available.

**Versioned source** · [PREPARED.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/PREPARED.md) · [FLATTENING.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FLATTENING.md) · [surface-run.example.json](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/examples/surface-run.example.json)
