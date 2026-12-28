---
title: Search R2
description: A research project on getting a language model that searches as it reasons to answer more accurately and search more efficiently.
thumbnail: /assets/images/search-r2/extractor.svg
thumbnail_alt: "Diagram: the relevant passages are pulled out of a long search result, and only those go into the model's answer"
period: Started January 2025
context: UMass Industry Mentorship Program
stack: [VeRL, Hugging Face Transformers, multi-GPU cluster]
order: 2
---

[Search-R1](https://arxiv.org/abs/2503.09516) trains a language model with reinforcement learning to decide, while it reasons, when to run a search and what to search for. I evaluated it to find where its question answering falls short, then worked on fixing those gaps.

- **Extraction:** I added an LLM step that pulls the relevant information out of the retrieved results. Answer accuracy went up by 5%.
- **Reward:** I proposed a new reward function for the reinforcement learning stage, aimed at making the model's searches more efficient and effective.
- **Training:** I ran multi-GPU training on a compute cluster with VeRL and Hugging Face Transformers.
