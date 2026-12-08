# Contributing to Vectolith Labs

Thanks for taking a look. These defaults apply to every repository in the organization
unless that repository has its own CONTRIBUTING.md.

## Before you open a PR

- Open an issue first for anything larger than a typo or a one-line fix.
- Keep changes scoped to one concern; separate refactors from behavior changes.
- Match the existing style of the file you are editing. No drive-by reformatting.

## Commits

Conventional-style subjects are preferred:

```
feat(quant): add Q3_K_M build
fix(merge): keep rope scaling when folding LoRA
docs: correct llama.cpp example
```

## Model and quantization changes

Quantizations are built from the standalone merged weights, not from the adapter.
If you change a build recipe, say which quantization levels you rebuilt and include
a before/after sample for at least one prompt.

## License

By contributing you agree your contributions are licensed under Apache 2.0.
