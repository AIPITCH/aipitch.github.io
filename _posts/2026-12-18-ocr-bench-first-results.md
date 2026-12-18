---
title: "OCR Bench publishes its first results"
date: 2026-12-18 09:09:21 +0000
description: AIPITCH compares 16 OCR and vision models on 101 images and explains how OCR Bench covers scene text recognition (STR).
excerpt: Qwen4 leads three of the four prompts in the updated OCR Bench results, including plain-text transcription, image description and fact extraction.
---

Reading a scanned document and reading a street sign in a photograph pose different challenges. Alongside optical character recognition (OCR) for documents, we test scene text recognition (STR), where a model may need to read lettering at an angle, in uneven light or against a busy background.

We developed OCR Bench at AIPITCH as part of our work on the AIL project. It gives OCR tools and vision models the same images and prompts, compares their answers against reference annotations, and records how long each model takes. Those results help teams shortlist models for the task they need to automate. [Explore OCR Bench](https://aipitch.eu/ocr-bench/).

## First results

The updated comparison adds `qwen4:latest` to the first run. Across two runs, 17 models processed 101 images with four prompts each, for 6,868 attempts. The report scored 230 failed or timed-out attempts as empty answers. [Read the full comparison](https://aipitch.eu/ocr-bench/eval_results/1797450757_comparison.html#overview).

`ornith-1.5:35b` served as the reference model. Among the other 16 models, `qwen4:latest` led all three tasks with explicit instructions. `qwen3.8:latest` scored highest when the prompt was empty.

| Prompt | Leading model | Primary metric | Mean score |
| --- | --- | --- | ---: |
| Plain-text OCR | `qwen4:latest` | EmbeddingGemma 2 cosine similarity | 0.938 |
| Image description | `qwen4:latest` | EmbeddingGemma 2 cosine similarity | 0.840 |
| Unstructured image facts | `qwen4:latest` | EmbeddingGemma 2 fact-matching F1 | 0.765 |
| Empty prompt | `qwen3.8:latest` | EmbeddingGemma 2 cosine similarity | 0.613 |

Cosine similarity measures how closely an answer matches the reference in meaning. Fact-matching F1 balances how many reported facts match the reference with how many reference facts the model recovers. When exact transcription matters, inspect the sample outputs for character-level errors as well.

For plain-text OCR, `qwen4:latest` averaged 25.7 seconds per image and scored 0.938. The runner-up, `qwen3.8:latest`, averaged 45.1 seconds and scored 0.930. For teams prioritising speed, `maternion/LightOnOCR-2:latest` averaged 16.3 seconds and scored 0.855 on the same setup. [See the plain-text OCR results](https://aipitch.eu/ocr-bench/eval_results/1797450757_comparison.html#p-plain-text-ocr).

We’ll publish new runs regularly in the results archive, where you can find comparison reports, downloadable scores, and the original run reports. [Follow OCR Bench results](https://aipitch.eu/ocr-bench/results.html).
