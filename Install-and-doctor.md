# Install and check your environment

Use the Docker launcher on Linux x86-64 with Docker Compose. For CUDA, the host also needs a working NVIDIA driver and the NVIDIA Container Toolkit. Run these commands in the shell where you will use the wiki examples.

```sh
git clone https://github.com/LimeGS/winding-field-cli.git
export PATH="$PWD/winding-field-cli/tools:$PATH"
wf docker-install
wf doctor
```

For the revision used in these guides, check out `c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53` in the clone before installing. The launcher selects a CPU or CUDA environment. Read the doctor report for the backend and optional dependencies needed for your chosen workflow. A successful CPU demo exercises a different path from a CUDA/Qual/SLIM run.

Run `wf` from one working directory throughout a tutorial. Host `data/` appears at `/data` and host `outputs/` at `/outputs` in the container. A file available elsewhere on the host needs a corresponding mount or a copy under `data/`. For a manual native installation, use `winding-field` with actual host paths. Continue with the [offline demo](Offline-demo).

**Versioned source** · [README.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/README.md) · [DOCKER.md](https://github.com/LimeGS/winding-field-cli/blob/c4a9dd597b7de1ace4ba7600bfbd8a1360c23c53/docs/DOCKER.md)
