---
language:
  - en
pipeline_tag: text-generation
library_name: pytorch
tags:
  - mathematics
  - from-scratch
  - small-language-model
datasets:
  - openai/gsm8k
# license: other
  - Code and notebooks: apache-2.0
  - Data shards: other (Records carry different licenses, so no single label fits.)
  - Model weights: apache-2.0
---

![GitHub Downloads (all assets, latest release)](https://img.shields.io/github/downloads/ZephyrStrike/EIM-Math-120M/latest/total)
![GitHub contributors](https://img.shields.io/github/contributors/ZephyrStrike/EIM-Math-120M?style=plastic&color=green)
![GitHub License](https://img.shields.io/github/license/ZephyrStrike/EIM-Math-120M?style=plastic)
![GitHub Issues](https://img.shields.io/github/issues/ZephyrStrike/EIM-Math-120M?style=plastic&color=red)
![GitHub Issues](https://img.shields.io/github/issues-closed/ZephyrStrike/EIM-Math-120M?style=plastic)

# EIM-Math-120M

A compact, decoder-only Transformer built from scratch for mathematics and computational reasoning. It is the first model of the **Engineering Intelligence Platform (EIP)**.

> **Status: in development.** No trained weights have been released, and no benchmark results exist yet.

## Design principle

The model proposes. Mathematical engines compute. Formal verifiers check what they can. The orchestrator authorizes. The evidence record establishes what happened.

A fluent answer from this model is not proof that it is correct.

## Architecture

| Property | Value |
|---|---|
| Parameters | 120,392,448 |
| Layers / hidden size | 12 / 768 |
| Attention | Causal grouped-query (12 query, 4 key/value heads) |
| Feed-forward | SwiGLU, 2,560 |
| Normalization / position | RMSNorm / RoPE |
| Context length | 4,096 tokens |
| Vocabulary | SentencePiece BPE, up to 40,000 |
| Embeddings | Tied |

## Training data

About 115M tokens (estimated by sampling with the project tokenizer), 973,253 documents, with a 2% validation split.

| Source | Documents | Tokens | License |
|---|---:|---:|---|
| Common Pile: arXiv (math-filtered) | 1,899 | 35.8M | Per document (CC BY, CC BY-SA, CC0, public domain) |
| Common Pile: Wikimedia (articles) | 41,715 | 26.2M | Per document (mainly CC BY-SA) |
| Common Pile: Python code | 12,332 | 24.2M | Per document (permissive, e.g. MIT, Apache-2.0, BSD) |
| DeepMind Mathematics | 908,475 | 23.0M | Apache-2.0 |
| Mathlib | 1,359 | 5.2M | Apache-2.0 |
| GSM8K (train split only) | 7,473 | 1.0M | MIT |

GSM8K test data and the DeepMind interpolation and extrapolation sets are held out. OpenWebMath is excluded.

### Data shards and licensing

Each Parquet record has `id`, `source`, `license`, `origin`, `split`, `text` and, where the source provides it, `attribution` (JSON).

**The shards are not covered by a single license.** Each record keeps its own license, including its attribution, notice and share-alike terms. The project's code license does not replace them. License labels come from the upstream datasets and may contain errors.

To report a licensing problem or request removal, open an issue with the record `id`.

## Chat format

Intended for the fine-tuned release (ChatML):

```text
<|im_start|>user
{question}<|im_end|>
<|im_start|>assistant
{answer}<|im_end|>
```

## Roadmap

- [x] Transformer implementation and parameter-count test
- [x] Training step and checkpoint resume (CPU, small configuration)
- [x] Full dataset build and manifest
- [x] Tokenizer trained on the full corpus
- [x] Data loader and training loop (tested on a tiny CPU model)
- [ ] Full-size training verified on GPU
- [ ] Pretraining (100M tokens)
- [ ] Chat fine-tuning
- [ ] Evaluation
- [ ] GGUF export for local inference
- [ ] Numerical engine, Lean 4 verification and agent sandbox

## Getting started

```bash
pip install torch sympy pytest
python -m pytest
```

1. Build the data with `eim_data_build.ipynb` on Kaggle (Internet on). Try `SCALE = 0.01` first.
2. Train with `eim_pretrain.ipynb` on a GPU. Benchmark with `MAX_STEPS = 10`, then set it to 0.

## Evaluation

| Benchmark | Score |
|---|---|
| Validation loss | _pending_ |
| GSM8K test accuracy | _pending_ |
| DeepMind interpolation | _pending_ |
| DeepMind extrapolation | _pending_ |

## Limitations

- A 120M-parameter model trained on about 115M tokens is a systems baseline. Expect frequent reasoning and arithmetic errors.
- English only in the current data plan.
- Not suitable for safety-critical, engineering sign-off or other high-stakes use.
- Outputs should be checked independently.

## Citation and acknowledgements

This project uses [Common Pile](https://huggingface.co/common-pile), [GSM8K](https://huggingface.co/datasets/openai/gsm8k), [DeepMind Mathematics](https://github.com/deepmind/mathematics_dataset) and [Mathlib](https://github.com/leanprover-community/mathlib4). Please cite the original works.
