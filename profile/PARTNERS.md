## Partners and upstream credits

Vectolith Labs builds on open work. The following projects and organizations make our releases possible.

### Qwen (Alibaba)

- Base models for the Ash Prime family. Ash Prime is trained on Qwen3-8B.
- License: Apache 2.0.

### Hugging Face

- Model hosting for [vectolith/ash-prime](https://huggingface.co/vectolith/ash-prime) and the GGUF releases.
- Hub tooling used by the fetch, merge and push scripts in this organization.

### ggml / llama.cpp

- The GGUF format and the quantization kernels behind every build in `ash-prime-GGUF`.
- https://github.com/ggml-org/llama.cpp · https://github.com/ggml-org/ggml

### Ollama

- Modelfiles and local serving instructions shipped with the quantized builds.

### Open source contributors

- Every dependency vendored by the training and emulation repositories. See each repository's lockfiles and `NOTICE` files for the full list.
