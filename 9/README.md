# Exercise 9 — LLM Evaluation

Lab covering quantitative and qualitative evaluation methodologies for large language models.

## Files

- `09_evaluation_exercise.ipynb` — Exercise notebook covering multiple evaluation paradigms.

## Topics Covered

- **Part A:** Multiple-choice benchmark evaluation.
- **Part B:** Statistical significance testing for benchmark comparisons.
- **Part C:** Intrinsic vs. extrinsic evaluation trade-offs.
- **Part D:** Open-ended generation evaluation with BERTScore.
- **Part E:** LLM-as-a-Judge workflows.

## API Key Note

The LLM-as-a-Judge section uses the OpenAI-compatible ScaDS.AI endpoint (`https://llm.scads.ai/v1`) and reads your key from the `SCADS_API_KEY` environment variable:

```bash
export SCADS_API_KEY="your-key-here"
```

Do not hardcode or commit API keys into notebooks.
