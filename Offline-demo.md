# Run the offline demo

After installation, this exercise generates its own CT, solves a field, extracts surfaces and renders a linked atlas. Use a fresh destination.

```sh
wf demo --output /outputs/demo
wf status /outputs/demo
```

Open `outputs/demo/index.html` on the host. Inspect a curved layer in the rotatable mesh preview, then open an image in `outputs/demo/flat/`. Keep the sibling `outputs/demo-ct.zarr` for the [first ROI walkthrough](First-ROI-to-VC3D).

| Inspect | What we observed on the example CPU run |
| --- | --- |
| `RUN.json` | `COMPLETE` |
| `FIELD.json` | `FIELD_READY` |
| `FLAT.json` | 17 charts covering 9,286 of 9,286 extracted faces |
| `demo-ct.zarr/TRUTH.json` | Synthetic curved layers, 4 µm voxels and an eight-voxel input period |

The face count refers to this generated mesh. It measures atlas coverage. A conclusion about papyrus requires [independent sheet evidence](Physical-sheet-validation).

**Versioned source** · [README.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/README.md) · [demo.py](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/src/winding_field/demo.py)
