---
title: "OCR Bench publishes its first results"
date: 2026-12-18 09:09:21 +0000
description: AIPITCH compares 15 OCR and vision models against a reference model on 101 images in the first OCR Bench evaluation.
excerpt: The first OCR Bench results show how model rankings change with the task, from reading text to describing images and extracting facts.
---

Choosing a model to read a scanned document is different from choosing one to describe a screenshot or extract facts from it. OCR Bench is an AIPITCH benchmarking framework developed in the context of the AIL project. It gives optical character recognition (OCR) tools and vision models the same images and prompts, compares their answers against reference annotations, and records how long each model takes. Those results help teams shortlist models for the task they need to automate. [Explore OCR Bench](https://aipitch.eu/ocr-bench/).

## First results

The first published run evaluated 16 models on 101 images across four prompts, for 6,464 attempts. The report scored 230 failed or timed-out runs as empty answers. Cosine similarity measures how closely an answer matches the reference in meaning. Fact-matching F1 balances how many reported facts match the reference with how many reference facts the model recovers. [Read the full comparison for run 1797450757](https://aipitch.eu/ocr-bench/eval_results/1797450757_comparison.html#overview).

`ornith-1.5:35b` served as the reference model for this test. The table shows the highest score among the other 15 models for each prompt.

| Prompt | Leading model | Primary metric | Mean score |
| --- | --- | --- | ---: |
| Plain-text OCR | `qwen3.8:latest` | EmbeddingGemma 2 cosine similarity | 0.930 |
| Image description | `qwen3.8:latest` | EmbeddingGemma 2 cosine similarity | 0.836 |
| Unstructured image facts | `qwen3.8:27b` | EmbeddingGemma 2 fact-matching F1 | 0.764 |
| Empty prompt | `qwen3.8:latest` | EmbeddingGemma 2 cosine similarity | 0.613 |

For plain-text OCR, `qwen3.8:27b` followed closely at 0.925. If response time matters, `maternion/LightOnOCR-2:latest` averaged 16.3 seconds on that prompt and scored 0.855, while `qwen3.8:latest` averaged 45.1 seconds and scored 0.930. These timings reflect the benchmark setup. When exact transcription matters, inspect the sample outputs for character-level errors as well as the semantic scores. [See the plain-text OCR results](https://aipitch.eu/ocr-bench/eval_results/1797450757_comparison.html#p-plain-text-ocr).

We’ll publish new runs regularly in the results archive, where you can find comparison reports, downloadable scores, and the original run reports. [Follow OCR Bench results](https://aipitch.eu/ocr-bench/results.html).
