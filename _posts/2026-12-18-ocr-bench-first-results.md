---
title: "OCR Bench publishes its first results"
date: 2026-12-18 09:09:21 +0000
description: AIPITCH compares 20 OCR and vision models on 101 images and shows how to weigh transcription errors, fact coverage and processing time.
excerpt: Qwen4 leads three of four prompts in OCR Bench. A street sign in Zürich illustrates why teams choosing a model should also check character errors and individual answers.
---

Reading a scanned document and reading a street sign in a photograph pose different challenges. Alongside optical character recognition (OCR) for documents, we test scene text recognition (STR), where a model may need to read lettering at an angle, in uneven light or against a busy background.

An analyst searching thousands of screenshots might use image descriptions to find login pages. If the analyst needs to find a particular domain name, a single misread character can hide a match.

We developed OCR Bench at AIPITCH as part of our work on the AIL project. It gives OCR tools and vision models the same images and prompts, compares their answers against reference annotations, and records how long each model takes. These measurements help teams shortlist models for the searches they run most often. [Explore OCR Bench](https://aipitch.eu/ocr-bench/).

## Results updated on 20 December 2026

The latest comparison adds Bonsai 2, LFM3-VL, Nemotron 3.5 Bolt and Molmo3. Across five runs, 21 models processed 101 images with four prompts each, for 8,484 attempts. The report scored 281 errors or timeouts as empty answers. [Read the full comparison](https://aipitch.eu/ocr-bench/eval_results/1797450757_comparison.html#overview).

We exclude `ornith-1.5:35b` from the rankings below because it supplied reference answers. Among the other 20 models, `qwen4:latest` led all three tasks with explicit instructions. `qwen3.8:latest` scored highest when the prompt was empty.

| Prompt | Leading model | Primary metric | Mean score |
| --- | --- | --- | ---: |
| Plain-text OCR | `qwen4:latest` | EmbeddingGemma 2 cosine similarity | 0.938 |
| Image description | `qwen4:latest` | EmbeddingGemma 2 cosine similarity | 0.840 |
| Unstructured image facts | `qwen4:latest` | EmbeddingGemma 2 fact-matching F1 | 0.765 |
| Empty prompt | `qwen3.8:latest` | EmbeddingGemma 2 cosine similarity | 0.612 |

## Choosing a model for the job

**Reading names and identifiers.** Cosine similarity measures how closely an answer matches the reference in meaning. The report now also gives character and word error rates (CER and WER). These count the edits needed to match the reference, divided by its length in characters or words. Lower is better. On plain-text OCR, Qwen4 had the lowest mean CER (12.4%) and WER (18.2%) among the 20 models. [See the metric definitions](https://aipitch.eu/ocr-bench/eval_results/1797450757_comparison.html#metrics).

In one Zürich street scene, Qwen4 scored 0.957 for similarity and 12.3% for character error. It read “P Promenade” and “P Opéra” where the reference says “Promenade” and “Opéra”. The photograph shows a parking symbol beside each name. A team indexing place names might want to omit the symbols, while an analyst looking for parking facilities might want to keep them. To compare the answers, open **Samples** under **plain-text-ocr** and search for `banner.01ea44a52725324a.png`. [View the photograph](https://github.com/AIPITCH/ocr-bench/blob/main/samples/banner.01ea44a52725324a.png) · [Inspect the samples](https://aipitch.eu/ocr-bench/eval_results/1797450757_comparison.html#p-plain-text-ocr).

**Finding facts for review.** Fact-matching F1 balances precision (how many reported facts match the reference) and recall (how many reference facts the model recovers). Qwen4 and Bonsai 2 scored almost the same on F1, at 0.765 and 0.762. Bonsai 2 recovered more reference facts on average (0.773 recall versus 0.758), while Qwen4 returned a higher proportion of matching facts (0.796 precision versus 0.779). If missing a detail is costly, compare recall. If analysts must check every returned fact, compare precision. Select **Show secondary scores** to see both. [Compare fact extraction](https://aipitch.eu/ocr-bench/eval_results/1797450757_comparison.html#p-image-facts-unstructured).

**Processing a large collection.** On the plain-text task, Indra OCR averaged 0.38 seconds per image with a mean CER of 30.4%. Qwen4 averaged 25.7 seconds with a mean CER of 12.4%. A team could test a fast first pass for indexing, then use a more accurate model on selected images. Check the timings and missed matches on a representative batch from your own collection. [Review model resource measurements](https://aipitch.eu/ocr-bench/eval_results/1797450757_comparison.html#model-resource-statistics).

We’ll publish new runs regularly in the results archive, where you can find comparison reports, downloadable scores, and the original run reports. [Follow OCR Bench results](https://aipitch.eu/ocr-bench/results.html).
