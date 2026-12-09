---
id: benchmark/mmmu-pro
type: benchmark
slug: mmmu-pro
schema_version: 4.0
title: MMMU-Pro
name: MMMU-Pro
category: Multimodal
description: 'A harder version of MMMU: text-answerable questions are filtered out, answer options grow to up to ten, and a vision-only setting embeds the question in the image.'
what_is_it: 'MMMU-Pro (Yue et al., September 2024; arXiv revision May 2025) is a robust version of the Massive Multi-discipline Multimodal Understanding and Reasoning (MMMU) benchmark. It rebuilds MMMU in three steps: it filters out questions that text-only models can answer, it augments the candidate options from four to up to ten, and it adds a vision-only input setting in which the question itself is shown inside a screenshot or photo. The final set has 1,730 questions across 30 subjects in six disciplines, each available in the standard text-plus-image form and the vision-only form.'
why_people_use_it: It removes shortcuts and guessing strategies, so it tests whether a model can see and read at once. The vision-only setting mimics real scenarios in which text and image arrive together. The abstract reports that performance is substantially lower on MMMU-Pro than on MMMU, giving a range of 16.8% to 26.9% across models.
examples:
- 'Name the Artist of <image 1>: (an Art question from the public Hugging Face set; the image and up to ten options accompany it)'
method: 'Models answer multiple-choice questions in two settings: standard (question text plus image, ten options) and vision-only (only an image that contains question and options). The overall MMMU-Pro score is the average of the two. The paper also tests OCR prompts and chain-of-thought reasoning, finding that OCR prompts have minimal effect while chain of thought generally improves results.'
metric: Accuracy = questions answered correctly / questions asked, in percent; the overall score averages the standard 10-option accuracy and the vision-only accuracy.
format: Multiple choice with up to ten options; image-based, including a vision-only version in which the question is part of the image. The public set also offers a 4-option standard variant.
limitations: The set builds on MMMU questions, so any problems in that source carry over. Scores differ between the standard and vision-only settings and between prompting styles, so a number needs its setting. Multiple choice with a fixed key cannot test open-ended answers. The questions and answers are public, so they can appear in training data.
citation: https://arxiv.org/abs/2409.02813
openness: open
openness_note: All 1,730 questions, images and answer letters are public on Hugging Face under Apache-2.0, in standard 10-option, standard 4-option and vision-only subsets.
worked_examples:
- task_type: Standard setting, circuit diagram (Engineering)
  input: <image 1> shows a 12 V source feeding a 4 ohm resistor in series with two 6 ohm resistors wired in parallel. What current does the source supply?
  options:
  - 0.5 A
  - 1.2 A
  - 1.5 A
  - 1.71 A
  - 2 A
  - 2.4 A
  - 3 A
  - 3.43 A
  - 4 A
  - 12 A
  success:
    answer: D — 1.71 A
    why: 'Reads both parallel branches from the diagram: 6 ohm in parallel with 6 ohm is 3 ohm, total 7 ohm, and 12 V / 7 ohm is about 1.71 A.'
  failure:
    answer: B — 1.2 A
    why: Counts only one of the two parallel resistors (4 + 6 = 10 ohm). The wiring is only in the image, so the question cannot be answered from the text alone, and the wrong letter scores zero.
  checks: Whether the model reads a circuit from the picture and reasons on it, instead of guessing from the wording, with ten options to blunt guessing.
  scoring: Accuracy (% correct) on the selected letter; the overall MMMU-Pro score averages the standard 10-option and vision-only accuracies.
- task_type: Vision-only setting, economics graph (Business)
  input: A screenshot shows a supply-and-demand graph in which the demand curve shifts right while supply stays put, followed by the question and ten lettered options, all inside the image. What happens to equilibrium price and quantity?
  options:
  - Price falls, quantity falls
  - Price falls, quantity rises
  - Price rises, quantity falls
  - Price rises, quantity rises
  - Price unchanged, quantity rises
  - Price rises, quantity unchanged
  - Both indeterminate
  - Price falls, quantity unchanged
  - Price unchanged, quantity falls
  - Both unchanged
  success:
    answer: D — Price rises, quantity rises
    why: 'Reads the question and the shifted curve from pixels, then applies the standard result: higher demand moves the market up the supply curve.'
  failure:
    answer: C — Price rises, quantity falls
    why: Treats the move as a leftward supply shift, a plausible misreading of which curve moved in the picture; the letter does not match the key.
  checks: Whether the model can read the question text and the figure together when everything arrives as one image.
  scoring: Accuracy (% correct) on the selected letter in the vision-only setting, averaged with the standard setting for the overall score.
tags:
- multimodal
- vision
- multiple-choice
- multidiscipline
updated: '2026-12-09'
sources:
- url: https://arxiv.org/abs/2409.02813
  title: 'MMMU-Pro: A More Robust Multi-discipline Multimodal Understanding Benchmark (arXiv:2409.02813)'
  trust: 0.95
- url: https://arxiv.org/html/2409.02813
  title: MMMU-Pro paper, full text (arXiv HTML)
  trust: 0.95
- url: https://huggingface.co/datasets/MMMU/MMMU_Pro
  title: MMMU/MMMU_Pro — Hugging Face dataset card (Apache-2.0)
  trust: 0.9
- url: https://github.com/MMMU-Benchmark/MMMU/tree/main/mmmu-pro
  title: MMMU-Pro inference and evaluation code (MMMU-Benchmark/MMMU)
  trust: 0.9
- url: https://mmmu-benchmark.github.io/
  title: MMMU project site and leaderboard
  trust: 0.9
---

## What It Tests

Whether a model **truly sees and reads** an image-based academic question.

- **Filtered** — questions that text-only models can answer were removed.
- **Harder options** — candidate options grew from four to up to ten.
- **Vision-only** — the question text sits inside a screenshot or photo.

**Who built it:** Xiang Yue, Tianyu Zheng, Yuansheng Ni and ten co-authors, including Wenhu Chen and Graham Neubig (arXiv, September 2024).

## How It Scores

**Accuracy** on multiple-choice answers: questions answered correctly / questions asked.

- **Overall score** — the average of the standard 10-option accuracy and the vision-only accuracy.
- **Random baseline** — random choice scores 12.8% (standard, 10 options) and 12.4% (vision-only) in the paper.
- **Prompting** — the paper compares OCR prompts (asking the model to transcribe the text first) and chain of thought (reasoning in writing before answering).

## Format

How the set was built, from the paper:

- **Text-only filter** — four open models answered each MMMU question without its image, ten times each; a question was dropped when at least three of the four answered it correctly in most trials. 1,800 questions were then sampled, 60 per subject.
- **Option augmentation** — GPT-4o proposed extra options, Claude 3.5 filtered them, and human experts reviewed twice; 70 questions without a clear link to their image were removed, leaving **1,730**.
- **Vision-only images** — annotators captured screenshots or photos of each question with varied backgrounds, fonts and font sizes.

**Data:** subsets `standard (10 options)`, `standard (4 options)` and `vision` on [Hugging Face](https://huggingface.co/datasets/MMMU/MMMU_Pro), each with 1,730 rows and an `answer` letter.

## Limitations

- **Inherits MMMU.** Issues in the source set carry over.
- **Setting matters.** Standard and vision-only scores differ; check which one, or the average, a number reports.
- **Public items.** Questions and answers can leak into training data.

## Example

From the public set on the Hugging Face dataset card (Apache-2.0), an Art question reads: "Name the Artist of <image 1>:"

- **Standard setting** — the model gets this text, the painting and up to ten artist names as options.
- **Vision-only setting** — the same question and options appear only as a screenshot or photo, and the model must read them from pixels.
- **Scoring** — the chosen letter is compared with the `answer` column.

## How To Run It

MMMU-Pro runs with **the maker's inference and evaluation scripts** in the `mmmu-pro` folder of the MMMU repository.

- **Run guide** — [MMMU-Pro folder README](https://github.com/MMMU-Benchmark/MMMU/tree/main/mmmu-pro): run an `infer_*.py` script with a model name, a mode (`cot` or `direct`) and a setting (10 options, 4 options or `vision`), then `python evaluate.py`.
- **Task data** — [MMMU/MMMU_Pro on Hugging Face](https://huggingface.co/datasets/MMMU/MMMU_Pro): the three subsets of 1,730 questions each.
- **Leaderboard** — [MMMU project site](https://mmmu-benchmark.github.io/): has an MMMU-Pro tab with overall, vision and standard columns.
- **Paper** — [arXiv 2409.02813](https://arxiv.org/abs/2409.02813).
