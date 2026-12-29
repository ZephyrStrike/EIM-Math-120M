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
---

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

Planned mix for the 100M-token baseline. Token counts are estimates.

| Source | Share | License |
|---|---:|---|
| Common Pile: arXiv (math-filtered) | 35% | Per document (CC BY, CC BY-SA, CC0, public domain) |
| Common Pile: Wikimedia | 25% | Per document |
| Common Pile: openly licensed code | 15% | Per document |
| DeepMind Mathematics | 20% | Apache-2.0 |
| Mathlib | 4% | Apache-2.0 |
| GSM8K (train split only) | 1% | MIT |

Every record carries its source and license. GSM8K test data and the DeepMind interpolation and extrapolation sets are held out. OpenWebMath is excluded because the rights to its underlying web pages are unresolved.

Some documents may carry share-alike terms. This table is not legal advice.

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
- [ ] Full dataset build and manifest
- [ ] Tokenizer trained on the full corpus
- [ ] Data loader and full training loop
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

To build the data, run `eim_data_build.ipynb` on Kaggle with Internet enabled. Start with `SCALE = 0.01`.

## Evaluation

| Benchmark | Score |
|---|---|
| Validation loss | _pending_ |
| GSM8K test accuracy | _pending_ |
| DeepMind interpolation | _pending_ |
| DeepMind extrapolation | _pending_ |

## Limitations

- A 120M-parameter model trained on about 100M tokens is a systems baseline. Expect frequent reasoning and arithmetic errors.
- English only in the current data plan.
- Not suitable for safety-critical, engineering sign-off or other high-stakes use.
- Outputs should be checked independently.

## Citation and acknowledgements

This project uses [Common Pile](https://huggingface.co/common-pile), [GSM8K](https://huggingface.co/datasets/openai/gsm8k), [DeepMind Mathematics](https://github.com/deepmind/mathematics_dataset) and [Mathlib](https://github.com/leanprover-community/mathlib4). Please cite the original works.
