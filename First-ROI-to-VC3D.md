# First ROI to VC3D

Start from the [offline demo](Offline-demo). This walkthrough uses its synthetic CT so two readers can inspect the same crop without downloading a scan or model weights. Commands use `wf` container paths. The Python snippet reads a receipt on the host, from the same working directory.

### 1. Solve the crop

```sh
wf run --source /outputs/demo-ct.zarr \
  --roi 2 22 2 30 4 52 --prediction classical --device cpu \
  --seed-stride 4 --until field --cache /outputs/roi-cache \
  --output /outputs/tutorial
wf status /outputs/tutorial
```

The requested stopping point leaves the run `PAUSED`. Open `outputs/tutorial/FIELD.json` and check `FIELD_READY`, shape ZYX `[20,28,48]`, world origin XYZ `[36,48,88]` and 4 µm spacing. The CPU run reached this point without establishing global convergence.

### 2. Export one sheet in the parent volume’s coordinates

This exercise explicitly selects the original LSCM route. It lets us specify the output frame and inspect all three coordinate TIFFs. The scan origin is `[20,40,80]` µm. Using the crop origin here would displace the segment when opened on the full CT.

```sh
FRAME=$(python3 -c 'import json; print(json.load(open("outputs/tutorial/FIELD.json"))["geometry"]["frame"])')
wf export-sheets --run /outputs/tutorial --levels 1 \
  --flattening-method original --output-frame-id "$FRAME" \
  --output-origin-xyz-um 20 40 80 --output-voxel-um 4 \
  --output /outputs/tutorial-sheet
```

Look in `outputs/tutorial-sheet/original/level-0000/`. The level receipt identifies raw value 1. `image.png` contains sampled CT, and `tifxyz/` contains the three coordinate arrays, metadata, validity mask and readback receipt. Our CPU export recorded `TIFXYZ_READBACK_VERIFIED` and 11,758,714 retained raster nodes. Raster density can be much higher than the resolution of the source CT.

![Exported coordinates over a synthetic CT slice, alongside the flattened CT](https://raw.githubusercontent.com/wiki/LimeGS/winding-field-cli/images/roi-to-tifxyz.png)

### 3. Inspect registration

Open the parent demo volume in a compatible VC3D setup and load the TIFXYZ directory as a segment. Select a valid interior pixel and inspect its position in the CT cross-sections. Repeat near a bend and near each end. The green overlay above projects the exported coordinates onto native slice 12 and can be inspected without VC3D. The published example checks file readback and this projection. Interactive VC3D readback remains a separate check. See [TIFXYZ in VC3D](TIFXYZ-in-VC3D) for units and invalid pixels, or [CT and ROI](CT-and-ROI) to replace the synthetic input with PHerc0175A.

**Versioned source** · [README.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/README.md) · [FLATTENING.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FLATTENING.md)
