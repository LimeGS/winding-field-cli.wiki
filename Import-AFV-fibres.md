# Import AFV fibres

An AFV supplies traced curves. On a CT run, `--fibres /data/scroll.afv` replaces fibre inference and tracing. Surface orientation and density still need observations. If you already have registered Lasagna predictions, supply [both inputs](Import-Lasagna-predictions).

Use AFV from the same acquisition. A CLI export carries calibrated geometry. With an external uncalibrated file, supply `--fibres-geometry /data/geometry.json` describing the frame, origin and spacing. Check physical extents against the planned ROI. Equal array dimensions alone leave scale and registration ambiguous.

During import, a worker can decode a block without keeping any curves. Curves intersecting support require clipping and persistence, so blocks per second depends on where the scan is being read. Compare kept curves, observed support, and the completion receipt `FIBRES.json` before interpreting a throughput change. Retain the original AFV and descriptor for replay.

**Versioned source** · [AFV-IMPORT.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/AFV-IMPORT.md) · [LASAGNA.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/LASAGNA.md)
