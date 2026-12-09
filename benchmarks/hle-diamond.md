---
id: benchmark/hle-diamond
type: benchmark
slug: hle-diamond
schema_version: 4.0
title: HLE-Diamond
name: HLE-Diamond
category: Frontier / Hardest
description: A refined 1,000-question subset of Humanity's Last Exam, split evenly into reasoning and knowledge questions, from the Center for AI Safety and Scale AI.
what_is_it: 'HLE-Diamond is a cleaned and refined subset of Humanity''s Last Exam (HLE), released on 22 September 2026 after a year-long process of cleaning and refinement with input from research communities. It has 1,000 questions: 500 reasoning and 500 knowledge, marked by a partition column. Artificial Analysis reports that 272 of the questions include an image. The maker positions it as a migration path for when frontier models reach the noise ceiling on the original HLE, and publishes recommended settings for runs with tools in addition to closed-book runs.'
why_people_use_it: It is a smaller, cleaner version of HLE that separates multi-step reasoning from stored expert knowledge, reported as two partitions. Artificial Analysis includes it in its Intelligence Index with a 10% weight.
method: Models answer without tools by default; the maker also gives recommended settings for runs with tools in the HLE GitHub repository. Artificial Analysis uses the official HLE system prompt, which asks for an explanation, an answer and a confidence score, and the official judge prompt and response format with an LLM judge (GPT-5.6 Luna, medium).
metric: Accuracy in percent (correct answers / questions) on all 1,000 questions, plus accuracy on each partition (reasoning, knowledge), as pass@1 (one attempt per question).
format: 0-shot, open answers, 1,000 questions; 272 include an image. Models without image input receive only the question text for those 272 in Artificial Analysis' run.
limitations: The dataset on Hugging Face is gated and the maintainers ask people not to re-share it; it carries a canary string. Scores are not comparable with scores on the full HLE, which uses 2,500 questions (2,158 text-only in Artificial Analysis' run), nor between closed-book and with-tools runs. Image handling and judge model change the result, so cite both.
citation: https://lastexam.ai/blog/hle-diamond
openness: open
openness_note: All 1,000 questions with answers are downloadable from the gated Hugging Face dataset under the MIT licence after accepting its conditions, and the maintainers ask that it not be re-shared.
worked_examples:
- task_type: Reasoning partition — discrete combinatorics
  input: 'How many permutations of {1, 2, 3, 4, 5, 6} have no fixed points (derangements) and also contain at least one 3-cycle? Give your Explanation, Answer, and Confidence.'
  success:
    answer: 'Explanation: Count derangements of length 6 by cycle-type partitions whose parts are all >= 2: (6) has 120, (4,2) has 90, (3,3) has 40, (2,2,2) has 15 (total 265). Only type (3,3) contains a 3-cycle. Answer: 40 Confidence: 95%'
    why: Enumerates all derangement cycle types without omitting or double-counting, so the LLM judge marks the exact integer answer 40 correct.
  failure:
    answer: 'Explanation: Pick a 3-cycle in C(6,3)*2 = 40 ways, then multiply by derangements of the remaining 3 elements (D_3 = 2) to get 80. Answer: 80 Confidence: 90%'
    why: Double-counts every (3,3) permutation because either of the two 3-cycles could be chosen first; the judge marks 80 wrong against the exact key 40.
  checks: Avoiding overcounting symmetric cycle structures in exact-answer combinatorics.
  scoring: Accuracy in percent (correct answers / questions) on all 1,000 questions, plus accuracy on each partition (reasoning, knowledge), as pass@1.
- task_type: Knowledge partition — specialist molecular biology
  input: 'In mammalian nonsense-mediated mRNA decay (NMD), which exon-junction-complex-associated kinase directly phosphorylates UPF1 after premature termination codon recognition? Give your Explanation, Answer, and Confidence.'
  success:
    answer: 'Explanation: When a translating ribosome stalls at a premature stop upstream of an exon-junction complex, SMG1 (with SMG8/SMG9) is activated within the SURF complex and phosphorylates UPF1. Answer: SMG1 Confidence: 92%'
    why: Names the exact kinase (SMG1) matching the unambiguous specialist key.
  failure:
    answer: 'Explanation: UPF2 and UPF3b bridge the exon-junction complex to UPF1 and trigger UPF1 phosphorylation during NMD activation. Answer: UPF2 Confidence: 85%'
    why: Confuses an activating binding partner (UPF2) with the catalytic kinase (SMG1); the LLM judge scores the named entity wrong.
  checks: Distinguishing exact mechanistic roles in deep domain-specific factual recall.
  scoring: Accuracy in percent (correct answers / questions) on all 1,000 questions, plus accuracy on each partition (reasoning, knowledge), as pass@1.
- task_type: Multimodal reasoning — physics circuit schematic (image + text)
  input: 'A provided circuit diagram shows an ideal op-amp with negative feedback, an input resistor R1 = 2 kOhm, and a feedback network of R2 = 6 kOhm in parallel with C = 10 nF. What is the DC voltage gain? Give your Explanation, Answer, and Confidence.'
  success:
    answer: 'Explanation: At DC (omega = 0), the capacitor acts as an open circuit, leaving pure resistive inverting feedback with gain -R2/R1 = -6/2 = -3. Answer: -3 Confidence: 95%'
    why: Reads the schematic topology and sign correctly and gives the exact DC gain -3.
  failure:
    answer: 'Explanation: With R1 = 2 kOhm and R2 = 6 kOhm in an op-amp feedback loop, gain magnitude is 1 + R2/R1 = 4. Answer: 4 Confidence: 88%'
    why: Applies the non-inverting gain formula instead of the inverting topology shown in the diagram and drops the minus sign; judged incorrect.
  checks: Grounding algebraic reasoning in visual circuit topology rather than defaulting to a generic gain formula.
  scoring: Accuracy in percent (correct answers / questions) on all 1,000 questions, plus accuracy on each partition (reasoning, knowledge), as pass@1.
tags:
- frontier
- expert-questions
- multimodal
- reasoning
- knowledge
updated: '2026-12-09'
sources:
- url: https://lastexam.ai/blog/hle-diamond
  title: Introducing HLE-Diamond (Humanity's Last Exam)
  trust: 0.95
- url: https://lastexam.ai
  title: Humanity's Last Exam — project site (HLE-Diamond release note)
  trust: 0.9
- url: https://huggingface.co/datasets/cais/hle-diamond
  title: cais/hle-diamond — Hugging Face dataset card (gated, MIT)
  trust: 0.9
- url: https://github.com/centerforaisafety/hle
  title: centerforaisafety/hle — official evaluation scripts
  trust: 0.9
- url: https://github.com/centerforaisafety/hle/blob/main/docs/evaluation-with-tools.md
  title: HLE evaluation with tools guide
  trust: 0.9
- url: https://arxiv.org/abs/2501.14249
  title: Humanity's Last Exam (arXiv:2501.14249)
  trust: 0.9
- url: https://artificialanalysis.ai/methodology/intelligence-benchmarking
  title: Artificial Analysis Intelligence Benchmarking Methodology (HLE-Diamond)
  trust: 0.85
related:
- benchmark/hle
- leaderboard/artificial-analysis
---

## What It Tests

The same **expert-level closed questions** as HLE, in a cleaned subset that splits skills.

- **Reasoning partition** — 500 questions that measure reasoning.
- **Knowledge partition** — 500 questions that measure expert knowledge.
- **Images** — 272 questions include an image (per Artificial Analysis).
- **Makers** — the HLE team at the Center for AI Safety and Scale AI, released 22 September 2026.

## How It Scores

**Accuracy**, overall and per partition, judged by an LLM against the key.

- **Default** — no tools, closed book.
- **Optional** — the maker publishes recommended settings for runs with tools.
- **Judge** — Artificial Analysis uses the official judge prompt and response format, one attempt per question (pass@1).

## Format

1,000 zero-shot open-answer questions, answered with an explanation, answer and confidence under the official system prompt.

- **Data** — gated Hugging Face dataset `cais/hle-diamond` (**MIT licence**); a `partition` column marks reasoning or knowledge, and other columns follow the HLE format.

## Limitations

- **Gated data.** Do not re-upload the dataset; it contains a canary string.
- **Not comparable with HLE.** Different question set, and tool use changes the number.
- **Image handling.** Text-only models see only the text of the 272 image questions.

## Example

No question is quoted here: the dataset is gated and the maintainers ask that it not be shared publicly. As the maker describes the format:

- **Each item** — an HLE-format question, optionally with an image, marked **reasoning** or **knowledge**.
- **Answer** — the model returns an explanation, an answer and a confidence.
- **Report** — the judge checks the answer; results give the overall rate and the rate for each partition.

## How To Run It

HLE-Diamond runs with **centerforaisafety/hle**, the maker's evaluation scripts (pass `--dataset cais/hle-diamond` to the HLE runner).

- **Run guide** — [HLE Simple Evaluation](https://github.com/centerforaisafety/hle#simple-evaluation) and [tool-use settings guide](https://github.com/centerforaisafety/hle/blob/main/docs/evaluation-with-tools.md): run `hle_eval/run_model_predictions.py` then `hle_eval/run_judge_results.py`.
- **Task data** — [cais/hle-diamond on Hugging Face](https://huggingface.co/datasets/cais/hle-diamond): gated MIT-licensed 1,000-question set (accept terms before downloading).
- **Paper** — [arXiv:2501.14249](https://arxiv.org/abs/2501.14249) (original HLE paper) and the [HLE-Diamond release post](https://lastexam.ai/blog/hle-diamond).
