# File formats and frames

| Format | Carries | Preserve with it |
| --- | --- | --- |
| CT Zarr v2 | Volume samples, possibly multiscale | Source identity, metadata, units, pyramid level and chunk availability |
| AFV | Fibre curves and metadata | Acquisition frame and geometry sidecar when needed |
| Lasagna manifest | References to surface-prediction channels | All referenced arrays and calibrated geometry |
| Field NPY or chunk checkpoint | One scalar per grid node | SHA-256, shape, frame, scale, support policy and sheet step |
| OBJ | Surface vertices and faces | Source field, raw level, coordinates and units |
| PNG texture and mask | Sampled intensity and pixel coverage | Geometry map, CT registration, pitch and component ID |
| TIFXYZ | Three per-pixel coordinate planes | Metadata, validity convention, destination volume and readback receipt |

A zero CT value can be a valid intensity. Use the acquisition’s declared invalid value or the support/validity mask applicable to the product. The mask for valid mesh geometry can include pixels where CT texture is missing. Audit texture coverage and geometric coverage separately.

**Versioned source** · [FORMATS.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FORMATS.md) · [PREPARED.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/PREPARED.md) · [FLATTENING.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FLATTENING.md) · [UVW.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/UVW.md)
