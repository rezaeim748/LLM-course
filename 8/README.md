# Exercise 8 — Parameter-Efficient Fine-Tuning (LoRA on Qwen3)

Lab demonstrating parameter-efficient fine-tuning of **Qwen3** using **Low-Rank Adaptation (LoRA)** for dialogue summarization on **DialogSum** (designed to run in Google Colab with a GPU).

## Files

- `Lab8_finetuning.ipynb` — Complete notebook covering data preparation, baseline evaluation, LoRA training, and post-fine-tuning comparison.

## Topics Covered

- Loading and inspecting the DialogSum dataset.
- Building instruction prompts and response-only label masking.
- Loading the base Qwen3 model and running a baseline evaluation.
- Attaching LoRA adapters, fine-tuning, re-evaluating, and saving the adapter weights.
