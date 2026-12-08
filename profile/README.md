<div align="center">

# Vectolith Labs

**Vector intelligence & monolithic systems.** We build models and the systems that run them.

[vectolith](https://github.com/vectolith) · [Hugging Face](https://huggingface.co/vectolith/ash-prime) · [PLUCO](https://github.com/vectolith/pluco-network)

</div>

### Overview

`vectolith-labs` is the release and tooling organization for the **Ash Prime** model family and the
**vR** emulation stack. Model content lives on Hugging Face under one repo per architecture;
this organization carries the build recipes, quantizations and packaging around it.

- https://huggingface.co/vectolith/ash-prime - Ash Prime standalone weights and LoRA adapter
- https://github.com/vectolith/ash-prime - training, merge and eval tooling

```mermaid
graph TD;
ash-prime --> ash-prime-GGUF
ash-prime --> tools
ash-prime --> eval
ash-prime-GGUF --> quant;
ash-prime-GGUF --> cards;

subgraph releases[Releases]
    quant[Quantized builds Q8_0 / Q6_K / Q5_K_M / Q4_K_M / Q3_K_M / Q2_K]
    cards[Model cards and licenses]
end

subgraph training[Training and tooling]
    tools[Merge, export and push scripts]
    eval[Identity and alignment eval suites]
end

ash_prime[<a href="https://github.com/vectolith/ash-prime" style="text-decoration:none;">ash-prime</a><br><span style="font-size:10px;">8B standalone model</span>];
ash_prime_gguf[<a href="https://github.com/vectolith-labs/ash-prime-GGUF" style="text-decoration:none;">ash-prime-GGUF</a><br><span style="font-size:10px;">GGUF quantizations</span>];
```

### Repositories

| Repository | What it is |
| --- | --- |
| [ash-prime](https://github.com/vectolith/ash-prime) | Ash Prime training, LoRA merge, eval and release scripts. Apache 2.0. |
| [ash-prime-GGUF](https://github.com/vectolith-labs/ash-prime-GGUF) | Quantized GGUF builds with llama.cpp and Ollama Modelfiles. |
| [vR](https://github.com/vectolith/vR) | PSP emulation stack. Private while in development. |

### Using the weights

```bash
# llama.cpp
huggingface-cli download vectolith/ash-prime-gguf ash-prime-8b-Q4_K_M.gguf --local-dir .
llama-cli -m ash-prime-8b-Q4_K_M.gguf -p "Who are you?"
```

```python
# transformers, full standalone weights
from transformers import AutoModelForCausalLM, AutoTokenizer
tok = AutoTokenizer.from_pretrained("vectolith/ash-prime")
model = AutoModelForCausalLM.from_pretrained("vectolith/ash-prime", dtype="bfloat16", device_map="auto")
```

### License

Model weights: Apache 2.0. Build recipes and scripts: Apache 2.0 unless a repository says otherwise.
