# Exercise 7 — Pre-training a Small GPT-2 from Scratch on TinyStories

End-to-end walkthrough of causal language model pre-training using a small GPT-2 architecture on the TinyStories dataset.

## Files

- `pre_training.ipynb` — Main notebook covering setup, tokenization, model initialization, training, and story generation.
- `requirements.txt` — Python package requirements.
- `assets/` — Supporting diagrams (`learning-rate.svg`, `one-forward-pass.svg`, `training-vs-inference-loop.svg`).

## Topics Covered

- Training vs. inference in causal language models (single forward pass vs. autoregressive loop).
- Loading TinyStories, configuring a tokenizer, and building causal LM labels via data collator.
- Configuring hyperparameters, training arguments, and running a pre-training loop.
- Comparing text generation before and after training.
