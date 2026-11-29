# Troubleshoot a run

| Symptom | First check | Next action |
| --- | --- | --- |
| Container cannot open an input | Does the path exist under its mount and do manifest-relative paths resolve? | Mount the whole input tree and use `/data/…` in container commands. |
| Preparation rejects scale or type | CT dtype and actual observation spacing for the selected level and stride | Select a compatible observation grid or supply registered external inputs. Preserve true voxel size. |
| Run pauses after building the field | Requested `--until` and `FIELD.json` status | Use the field or continue the saved run. |
| Plan exceeds memory or disk | Grid estimates and which stage dominates | Crop, change the relevant pitch or reduce simultaneous workers. Re-run the plan. |
| Empty or fragmented export | Raw W level, `sheet_step`, support and components | Inspect field ranges and test one supported crop. |
| Joined tiles show steps | Worst overlaps in `SEAMS.json`, prior registration and tile support | Inspect those seams on CT and compare with a single-block reference crop. |
| Export is shifted in VC3D | Parent CT acquisition, axis order, origin, units, level | Test the [worked coordinate conversion](Coordinates-and-sampling) on one known point. |
| Resume rejects a changed request | Input hashes, compatibility message, existence of downstream artifacts | Preserve the old output and use [the relevant recovery workflow](Stop-resume-and-extend). |

For an issue report, include the revision, sanitized command, relevant stage receipt, exit code and smallest reproducible crop. Identify the last durable output and the expected result.

**Versioned source** · [README.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/README.md) · [FIELD-CONVERGENCE.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/FIELD-CONVERGENCE.md) · [DOCKER.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/DOCKER.md)
