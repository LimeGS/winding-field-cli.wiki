# Winding Field CLI

Build a winding field from a scroll CT, extract a candidate sheet at a chosen level, and inspect it on the original scan.

![Workflow from CT through observations and field construction to meshes and flattened CT](https://raw.githubusercontent.com/LimeGS/winding-field-cli/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/assets/workflow-banner.png)

| I want to… | Start here |
| --- | --- |
| See a complete result without downloading scroll data | [Run the offline demo](Offline-demo) |
| Follow one crop from CT to a segment I can inspect | [First ROI to VC3D](First-ROI-to-VC3D) |
| Process a whole scroll on larger GPUs | [Choose Schwarz or tiles](Schwarz-or-tiles) · [Run the tile workflow](Whole-scroll-tiles) |
| Recover an interrupted job | [Stop, resume or extend](Stop-resume-and-extend) |

**When interpreting a result**, read the [numerical receipt](Numerical-receipts), identify the [property Lean can certify](Lean-formalization), and check [which physical sheet the output follows](Physical-sheet-validation). Each uses different evidence.

## Wiki contents

### Getting started

- [Install and check your environment](Install-and-doctor)
- [Run the offline demo](Offline-demo)
- [First ROI to VC3D](First-ROI-to-VC3D)

### Inputs and coordinates

- [Choose CT and crop an ROI](CT-and-ROI)
- [Coordinates, grids and strides](Coordinates-and-sampling)
- [Import AFV fibres](Import-AFV-fibres)
- [Import Lasagna predictions](Import-Lasagna-predictions)
- [Start from an external field](External-fields)

### Field construction

- [What a winding field means](What-W-means)
- [Choose between Schwarz and tiles](Schwarz-or-tiles)
- [Whole-scroll tiles and merge](Whole-scroll-tiles)
- [Experimental two-level Schwarz](Experimental-Schwarz)
- [Field convergence and stopping](Field-convergence)

### Surfaces and exports

- [Choose a W level](Choose-a-W-level)
- [Extract a mesh](Extract-a-mesh)
- [Flatten a sheet and sample CT](Flatten-and-texture)
- [Inspect TIFXYZ in VC3D](TIFXYZ-in-VC3D)

### Operating a run

- [Read a run directory](Run-directory)
- [Stop, resume or extend a run](Stop-resume-and-extend)
- [Size CPU, GPU, RAM, disk and workers](Resources-and-performance)
- [Troubleshoot a run](Troubleshooting)

### Validation and reference

- [Read numerical receipts](Numerical-receipts)
- [Lean formalization](Lean-formalization)
- [Can I trust this sheet?](Physical-sheet-validation)
- [Command reference](Command-reference)
- [File formats and frames](File-formats)
- [Glossary](Glossary)

The CLI guides and local CPU examples correspond to [CLI c4a9dd5](https://github.com/LimeGS/winding-field-cli/tree/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53) and its [pinned numerical core](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/provenance/core.json). The Lean guide identifies the separate verifier revision. For flags on another revision use the installed command’s `--help`.
