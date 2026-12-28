---
title: MindSLM
description: Small language models fine-tuned on mental health counseling transcripts, scored against professional therapists' responses.
thumbnail: /assets/images/mindslm/overlap.svg
thumbnail_alt: "Diagram: a therapist's response and the model's response side by side, with the wording they share highlighted in both"
period: September to December 2024
context: "CS682: Neural Networks, UMass Amherst"
stack: [Qwen2.5, Llama 3.2, QLoRA]
order: 3
---

MindSLM was my final project for CS682: Neural Networks. The goal was a small language model for private counseling.

- **Data:** I gathered and processed datasets of mental health counseling transcripts.
- **Training:** I fine-tuned Qwen2.5 and Llama 3.2 with QLoRA. Their ROUGE-L F1 scores against professional therapists' responses rose 61% over the base models.
- **Evaluation:** I built an evaluation framework that combines ROUGE, BERTScore and an LLM as the judge.
