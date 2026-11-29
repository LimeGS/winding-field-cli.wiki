# Command reference

| Task | Entry point |
| --- | --- |
| Check installation or generate synthetic data | `wf doctor`, `wf demo` |
| Estimate or execute a CT workflow | `wf plan`, `wf run` |
| Inspect or continue a saved workflow | `wf status`, `wf field`, `wf resume`, `wf render` |
| Request automatic global stopping or read opted-in progress diagnostics | `wf field-converge`, `wf field-advice` |
| Plan, run and join tiles | `wf scroll plan`, `wf scroll tiles`, `wf scroll merge` |
| Extract from a prepared field | `wf prepared mesh`, `wf prepared surfaces`, `wf prepared ranges` |
| Render or export a chosen surface | `wf scroll render-ct`, `wf export-sheets` |
| Explore alternate direct-field TIFXYZ workflows | `wf tifxyz --help`, `wf verify-tifxyz --help` |

Use `wf --help` for the full installed command tree and append `--help` to the specific subcommand for flags, units and defaults. Where accepted, `--cli-config` sets typed defaults for a command, explicit flags override them, and paths in that file resolve relative to it. A prepared command’s `--config` can instead name its scientific recipe.

**Versioned source** · [README.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/README.md) · [CLI-FLAGS.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/CLI-FLAGS.md)
