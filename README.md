# GPT from scratch

A GPT-style language model built from scratch in PyTorch: tokenizer, attention, the model, pretraining and fine-tuning. Alongside the model, I measure where the time and memory go (attention cost, KV cache, training throughput).

Write-up: TODO link to the portfolio project page.

## Progress

| Stage | What | Status |
|---|---|---|
| 1 | Tokenization and data loading | ⬜ |
| 2 | Attention (self → causal → multi-head) | ⬜ |
| 3 | GPT model and text generation | ⬜ |
| 4 | Pretraining, loading GPT-2 weights | ⬜ |
| 5 | Fine-tuning (classification, instructions) | ⬜ |

## Layout

```
src/gpt/       the model code (importable package)
tests/         pytest tests
notebooks/     one walkthrough per stage; imports from src/gpt
benchmarks/    measurements: attention scaling, KV cache, throughput
scripts/       long-running jobs (pretraining, fine-tuning)
```

## Setup

```bash
uv sync --extra dev        # or: pip install -e ".[dev]"
uv run pytest
uv run jupyter lab
```

## Acknowledgements

Built while following Sebastian Raschka's *Master and Build Large Language Models* course and his book *Build a Large Language Model (From Scratch)*.
