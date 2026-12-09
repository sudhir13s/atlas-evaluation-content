---
id: benchmark/longbench-v2
type: benchmark
slug: longbench-v2
schema_version: 4.0
title: LongBench v2
name: LongBench v2
category: Long Context
description: 503 hard multiple-choice questions over contexts from 8k to 2M words, testing deep understanding and reasoning across six real-world long-context task types.
what_is_it: LongBench v2 (Bai et al., December 2024; Tsinghua University and Zhipu.AI, published at ACL 2025) has 503 multiple-choice questions with four options each, over contexts of 8k to 2M words. Data came from 97 annotators, described as nearly 100 highly educated people with diverse professional backgrounds; each question passed an automated check (it is dropped as too easy if all three of GPT-4o-mini, GLM-4-Air and GLM-4-Flash answer it) and a manual review. The paper labels 192 questions easy and 311 hard.
why_people_use_it: It targets long-context problems that need deep understanding and reasoning across real-world tasks; annotators were told not to write basic information-retrieval questions. The paper reports human experts at 53.7% accuracy under a 15-minute limit (2024 paper).
examples:
- Which methods were used to collect data in the study? (a single-document QA question style for academic papers, listed in the paper's Appendix B; real items add four options and a long context)
method: 'The paper uses two settings: zero-shot, and zero-shot with chain-of-thought (the model first writes a chain of thought, then gives the final answer). Inputs longer than a model''s context window are truncated from the middle.'
metric: Accuracy = questions answered correctly / questions asked, in percent; random guessing scores 25%.
format: 'Four-option multiple choice over long contexts: 180 short (under 32k words), 215 medium (32k-128k) and 108 long (over 128k) questions, in six task categories.'
limitations: Four options give a 25% guessing baseline. Models with smaller context windows see middle-truncated inputs, so their scores reflect truncation too. Multiple choice does not test long-form writing.
citation: https://arxiv.org/abs/2412.15204
openness: open
openness_note: All 503 questions, contexts and answer keys are public on Hugging Face under Apache-2.0, and the evaluation code is in the THUDM/LongBench GitHub repository.
worked_examples:
- task_type: Single-document QA over a full novel
  input: 'Context: the entire text of a novel (tens of thousands of words). Question: Which explanation best accounts for the protagonist''s decision to abandon the inheritance in the final chapter?'
  options:
  - She never wanted the money and says so in the opening scene.
  - She abandons it because of the argument with her brother described just before the final chapter.
  - A promise made to her dying mother in Chapter 2, reinforced by the guilt she voices in Chapter 19.
  - The estate's lawyer tells her the inheritance is worthless.
  success:
    answer: C — a promise made to her dying mother in Chapter 2, reinforced by the guilt she voices in Chapter 19, which together explain the final-chapter choice.
    why: The correct option requires integrating a setup introduced early with its payoff far later — reasoning across chapters, not locating one passage.
  failure:
    answer: B — she abandons the inheritance because of the argument with her brother just before the final chapter.
    why: 'Incorrect answer from a locally plausible nearby passage: the distractor paraphrases the most recent scene, but the model missed that the true cause was set up chapters earlier and never combined the two distant passages.'
  checks: Whether a model reasons over information separated by long spans of context rather than picking the answer nearest the question.
  scoring: Accuracy over 4-option questions (25% random baseline); the parsed letter is compared to the gold answer.
- task_type: Code-repository understanding
  input: 'Context: an entire Python repository (many files, tens of thousands of tokens). Question: If the signature of the internal helper `_normalize_path()` in utils/io.py is changed to return a list instead of a string, which part of the codebase breaks first at runtime?'
  options:
  - The unit tests in tests/test_utils.py, which only check `_normalize_path` in isolation.
  - The `load_config()` function in config/loader.py, which concatenates the return value with a string suffix.
  - The CLI entrypoint in main.py, which never imports the helper.
  - Nothing breaks; the change is backward-compatible.
  success:
    answer: B — `load_config()` in config/loader.py concatenates the helper's return value with a string, which raises a TypeError once a list is returned.
    why: Correct only by tracing the helper's call sites across files and finding the one that assumes a string return — a cross-file dependency, not a local read.
  failure:
    answer: A — the unit tests in tests/test_utils.py break because they assert on the old string return.
    why: 'Locally plausible but wrong: the tests are the nearest reference to the helper, but the question asks what breaks at runtime; the model missed the distant string-concatenation call site in config/loader.py.'
  checks: Whether a model follows a symbol's usage across many files rather than reasoning only about the file it is defined in.
  scoring: Accuracy over 4-option questions (25% random baseline); the parsed letter is compared to the gold answer.
- task_type: Multi-document QA
  input: 'Context: five news articles from different dates covering the same corporate merger (tens of thousands of tokens). Question: What was the final approved acquisition price, and how did it change from the first offer?'
  options:
  - $4.2 billion, unchanged from the initial offer reported in the first article.
  - $3.8 billion, the figure quoted in the most recent article's headline.
  - $4.5 billion, raised from an initial $4.2 billion after regulators required a sweetened bid, per the second and fifth articles.
  - $4.2 billion, the only price mentioned anywhere in the coverage.
  success:
    answer: C — $4.5 billion, raised from the initial $4.2 billion offer, after the regulatory demand described in the second article and the revised figure in the fifth.
    why: Requires combining the original offer from one article with the revised, approved figure from another dated article — the change is stated in no single document.
  failure:
    answer: B — $3.8 billion, the figure in the most recent article's headline.
    why: 'Wrong nearby passage: the model grabbed a prominent headline number (which referred to a rejected counter-bid) instead of reconciling the offer and final price across the two relevant articles.'
  checks: Whether a model reconciles evolving facts across separately-dated documents rather than trusting one salient figure.
  scoring: Accuracy over 4-option questions (25% random baseline); the parsed letter is compared to the gold answer.
- task_type: Long-dialogue history understanding
  input: 'Context: a very long customer-support chat log spanning weeks (tens of thousands of tokens). Question: What is the current status of the customer''s refund request as of the final message?'
  options:
  - Pending — the agent said early on it would be 'reviewed within 48 hours'.
  - Approved and paid — an early message promised the refund would be processed.
  - Denied, then reopened — it was rejected mid-thread for a missing receipt, but the customer later supplied it and an agent reinstated the request near the end.
  - Never requested — the log only discusses a product exchange.
  success:
    answer: C — denied for a missing receipt partway through, then reopened after the customer supplied the receipt and a later agent reinstated it.
    why: The current status only emerges by following the status through several distant turns; an early message alone gives a stale answer.
  failure:
    answer: A — pending, since an agent said it would be reviewed within 48 hours.
    why: 'Anchored on an early passage: the model reported the initial status and missed the later denial-and-reopening turns that changed it, failing to integrate the distant updates.'
  checks: Whether a model tracks a state that evolves across a long dialogue rather than reporting an early, now-stale value.
  scoring: Accuracy over 4-option questions (25% random baseline); the parsed letter is compared to the gold answer.
- task_type: Long structured-data understanding
  input: 'Context: a large spreadsheet-style table of quarterly sales by region and product line, rendered as text (tens of thousands of tokens). Question: Which region had positive sales growth in every quarter of the year?'
  options:
  - North — it had the single highest quarter in the table.
  - West — its sales rose in Q1, Q2, and Q3 but fell in Q4.
  - South — its quarter-over-quarter figures increase in all four quarters, the only region with no decline.
  - East — it had the highest annual total.
  success:
    answer: C — South, whose quarter-over-quarter values rise in all four quarters, the only region never showing a decline.
    why: Requires scanning every region's full row and checking the monotonic condition across all four columns — not reading a single cell.
  failure:
    answer: A — North, because it contains the single highest quarterly value in the table.
    why: 'Salient-cell error: the model picked the region with the biggest one-quarter number instead of testing the ''positive growth in every quarter'' condition across all four columns, which North fails.'
  checks: Whether a model evaluates a condition across an entire structured row rather than seizing on one extreme value.
  scoring: Accuracy over 4-option questions (25% random baseline); the parsed letter is compared to the gold answer.
tags:
- long-context
- reasoning
- multiple-choice
updated: '2026-12-09'
sources:
- url: https://arxiv.org/abs/2412.15204
  title: 'LongBench v2: Towards Deeper Understanding and Reasoning on Realistic Long-context Multitasks (Bai et al., 2024)'
  trust: 0.95
- url: https://arxiv.org/html/2412.15204
  title: LongBench v2, full text (arXiv HTML)
  trust: 0.95
- url: https://aclanthology.org/2025.acl-long.183/
  title: LongBench v2 (ACL 2025)
  trust: 0.95
- url: https://longbench2.github.io/
  title: LongBench v2 — project site and leaderboard
  trust: 0.9
- url: https://huggingface.co/datasets/zai-org/LongBench-v2
  title: zai-org/LongBench-v2 dataset card (Hugging Face, Apache-2.0)
  trust: 0.9
- url: https://github.com/THUDM/LongBench
  title: THUDM/LongBench repository
  trust: 0.9
- url: https://github.com/EleutherAI/lm-evaluation-harness/tree/main/lm_eval/tasks/longbench2
  title: EleutherAI lm-evaluation-harness — LongBench v2 task
  trust: 0.9
related:
- benchmark/aa-lcr
---

## What It Tests

**Understanding and reasoning over long, real documents**, not passage lookup. Six task categories:

- single-document QA and multi-document QA
- long in-context learning
- long-dialogue history understanding
- code-repository understanding
- long structured-data understanding

**Who built it:** Bai et al. at Tsinghua University and Zhipu.AI (arXiv, December 2024; ACL 2025), with questions written by 97 annotators.

## How It Scores

**Accuracy** on 503 four-option questions: questions answered correctly / questions asked. Random guessing scores 25%.

- **Human baseline** — the paper reports human experts at **53.7%** within a 15-minute limit per question.
- **Difficulty split** — 192 questions are labelled easy and 311 hard, and results are often broken down this way.
- **Settings** — zero-shot, and zero-shot with **chain-of-thought** (the model reasons in writing before answering).

## Format

The long context and a four-option question go in the prompt. Contexts run from 8k to 2M words:

| Length group | Words | Questions |
|---|---|---|
| Short | under 32k | 180 |
| Medium | 32k-128k | 215 |
| Long | over 128k | 108 |

**Data:** one 503-row split on [Hugging Face](https://huggingface.co/datasets/zai-org/LongBench-v2) (Apache-2.0), with fields for domain, difficulty, length, question, four choices, answer letter and context.

## Limitations

- **Guessing floor.** 25% by chance.
- **Truncation.** Inputs beyond a model's window are cut from the middle.
- **Multiple choice.** Long-form writing is not tested.

## Example

From the paper's Appendix B, a question style for **single-document QA over academic papers**: "Which methods were used to collect data in the study?"

- **Real item shape** — such a question comes with a whole paper as context and four options, one correct.
- **Why no full item here** — the appendix lists question styles without options, and full items carry contexts tens of thousands of words long.
- **Scoring** — the model's chosen letter is compared with the key.

## How To Run It

LongBench v2 runs via **THUDM/LongBench**, the maker's evaluation scripts.

- **Run guide** — [LongBench v2 evaluation steps](https://github.com/THUDM/LongBench#%EF%B8%8F-how-to-evaluate-on-longbench-v2): serve the model via vLLM, configure `config/`, and run `pred.py` (add `--cot` for chain-of-thought) and the scoring script.
- **Task data** — [zai-org/LongBench-v2 on Hugging Face](https://huggingface.co/datasets/zai-org/LongBench-v2): 503 Apache-2.0 multiple-choice items.
- **Leaderboard** — [longbench2.github.io](https://longbench2.github.io/): official results table.
- **Paper** — [arXiv:2412.15204](https://arxiv.org/abs/2412.15204).
- **Common runner** — [lm-evaluation-harness task](https://github.com/EleutherAI/lm-evaluation-harness/tree/main/lm_eval/tasks/longbench2): third-party harness most labs use.
