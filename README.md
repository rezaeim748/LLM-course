# Large Language Models — Course Exercises

Course exercises, notebooks, supporting materials, and solutions for the **Large Language Models** module (M.Sc. Computer Science, TU Dresden, WiSe 2026/27).

> **Note:** These folders contain university course exercise materials, provided lecture/lab resources, and accompanying solution notebooks. Individual files reflect coursework exploration and guided labs rather than standalone production systems.

## Repository Contents

| Folder | Topic | Key Files |
| --- | --- | --- |
| [1/](./1/) | Introduction to HPC (TU Dresden ZIH) | `Introduction_to_HPC_WiSe_2026-27.pptx`, `file system usage summary.docx` |
| [2/](./2/) | Word Representations — Tokenization & Embeddings | `lab2_word_representations.ipynb`, `lab2_word_representations_solution.ipynb` |
| [3/](./3/) | Neural Networks with PyTorch | `lab3_Neural_Networks.ipynb`, `lab3_Neural_Networks_Solution.ipynb`, `wdbc.data` |
| [4/](./4/) | Attention & Neural Machine Translation (EN → DE) | `Lab4-Attention-questions.ipynb`, `Lab4-Attention-answer.ipynb`, `eng-deu.tsv` |
| [5/](./5/) | LLM Data Curation Pipeline | `Lab5.ipynb`, `Lab5_SOLUTION.ipynb` |
| [6/](./6/) | Transformer Architectures (Encoder / Decoder / Encoder–Decoder) | `src/*.ipynb`, `src/solution/*.ipynb`, `pyproject.toml` |
| [7/](./7/) | Pre-training a Small GPT-2 from Scratch on TinyStories | `pre_training.ipynb`, `requirements.txt`, `assets/` |
| [8/](./8/) | Parameter-Efficient Fine-Tuning (LoRA on Qwen3) | `Lab8_finetuning.ipynb` |
| [9/](./9/) | LLM Evaluation (MC, Significance, BERTScore, LLM-as-a-Judge) | `09_evaluation_exercise.ipynb` |

## Setup

Most exercises run in Python 3 with Jupyter Notebook/Lab or Google Colab (GPU recommended for Labs 4, 7, and 8):

- Exercise 6 includes a `pyproject.toml`.
- Exercise 7 includes a `requirements.txt`.
- Exercise 9's LLM-as-a-Judge section reads `SCADS_API_KEY` from your environment (`os.environ.get("SCADS_API_KEY", "YOUR_API_KEY")`). Never commit real API keys.
