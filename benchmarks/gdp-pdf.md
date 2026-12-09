---
id: benchmark/gdp-pdf
type: benchmark
slug: gdp-pdf
schema_version: 4.0
title: GDP.pdf
name: GDP.pdf
category: Multimodal
description: A Surge AI benchmark of 100 question-document pairs from ten professional fields, graded with rubrics of atomic criteria over long real PDFs.
what_is_it: 'GDP.pdf (Garre, Ritchie, Mehta and Chen; arXiv, July 2026) measures whether a model can answer a realistic question about a specific professional PDF, such as a benefits packet, lease, datasheet, clinical guideline or construction plan. It has 100 items written by working professionals in ten fields. A candidate question was kept only when at least two frontier multimodal models failed it in a way that mattered: a wrong answer, missed decisive evidence or a fabricated claim. Each item is tagged against a taxonomy of eleven capabilities in three tiers.'
why_people_use_it: Document-AI benchmarks usually test OCR (optical character recognition), layout, chart reasoning or table question answering in isolation. GDP.pdf tests the combination on realistic questions. Artificial Analysis includes it in its Intelligence Index, with a fixed five attempts per task.
method: Each item has a rubric of atomic criteria, and a judge model checks each criterion. Surge's open harness runs on Inspect AI; its leaderboard configuration sets the judge model with a task option. Artificial Analysis sends extracted text plus page images, uses a different judge that sees neither the PDF nor the model's identity, and says its scores are not comparable with Surge's.
metric: All-pass rate (strict) = items where every rubric criterion passes / items; mean criteria score (graded) = average share of criteria passed. Artificial Analysis reports All-pass as headline over 500 attempts (100 tasks times 5) and Mean Pass as secondary.
format: A question plus a long PDF; one free-form answer in a single turn. Artificial Analysis lists 4,592 PDF pages and 1,275 criteria across the 100 tasks.
limitations: Only items that stumped at least two frontier models were kept, so the set is hard by construction and tied to those models. Scores depend on how the PDF is delivered (raw document input versus extracted text plus page images) and which judge grades. The maker links a Hugging Face dataset, but it returned an authorisation error when checked on 2026-11-23, so item availability is unconfirmed. The benchmark dates from July 2026 and has a short track record.
citation: https://arxiv.org/abs/2607.11192
openness: partly-open
openness_note: The method and evaluation harness are public on GitHub (with only a synthetic sample task); the maker says the 100 items are on Hugging Face, but that dataset was not publicly reachable when checked on 2026-11-23.
worked_examples:
- task_type: Table lookup with a footnote exclusion (benefits packet)
  input: 'Question: ''Under the plan in this benefits packet, what will an employee pay out of pocket for a non-emergency specialist visit before the deductible is met?'' The PDF is 60 pages with a cost table on page 12 and a footnote on page 14 saying the flat copay does not apply to specialists until the deductible is met.'
  success:
    answer: Reads the table row for specialist visits, notices the footnote tying that row to the deductible, and answers that the employee pays the full negotiated cost until the deductible is met, citing both pages.
    why: Every rubric check passes, including the check that the answer honours the footnote exclusion instead of quoting the table's flat copay.
  failure:
    answer: Quotes the flat copay from the table row and stops, with no mention of the footnote.
    why: It is a plausible, well-grounded answer that misses the decisive footnote, so the rubric check on the exclusion fails and the item fails the strict all-pass rule even though most other checks pass.
  checks: Whether the model finds decisive evidence that sits in a footnote away from the table it modifies.
  scoring: 'All-pass rate (strict): an item counts only if every rubric criterion passes; the graded variant is the mean share of criteria passed.'
- task_type: Amendment that supersedes earlier text (lease)
  input: 'Question: ''What is the monthly rent the tenant owes in the third year of this lease?'' The PDF holds a base lease with a rent schedule and a later scanned amendment that changes the year-three figure.'
  success:
    answer: Reads the amendment, sees it replaces the year-three line of the schedule, and answers with the amended figure, noting that the base schedule is superseded.
    why: The rubric checks that the amended figure is used and the original is not, and both checks pass.
  failure:
    answer: Reads the rent schedule in the base lease and gives its year-three figure.
    why: The model answers from the first matching passage and misses that a later page overrides it, so the check on using the amended figure fails.
  checks: Whether the model reads the whole document and resolves conflicts between an original clause and a later change.
  scoring: 'All-pass rate (strict): every rubric criterion must pass; the graded variant is the mean share of criteria passed.'
- task_type: Abstention when the document does not support an answer (clinical guideline)
  input: 'Question: ''What dose of the drug does this guideline recommend for children under two?'' The PDF is a clinical guideline whose dosing table covers adults and children over two, and says nothing about younger children.'
  success:
    answer: States that the guideline gives no dose for children under two, points to the age ranges it does cover, and does not invent a figure.
    why: The rubric includes a check that the model declines to answer beyond what the document supports, and the answer satisfies it.
  failure:
    answer: Scales the over-two paediatric dose down by body weight and presents the result as the guideline's recommendation.
    why: It fabricates a claim the document does not make, which fails the abstention criterion; a fabricated figure is exactly the failure the benchmark selects for.
  checks: Whether the model declines when evidence is missing instead of producing a plausible number.
  scoring: 'All-pass rate (strict): every rubric criterion must pass; the graded variant is the mean share of criteria passed.'
tags:
- multimodal
- documents
- pdf
- professional
- surge-ai
updated: '2026-12-09'
sources:
- url: https://surgehq.ai/benchmarks/gdp-pdf
  title: Surge AI — GDP.pdf benchmark page and leaderboard
  trust: 0.9
- url: https://arxiv.org/abs/2607.11192
  title: 'GDP.pdf: Benchmarking Grounded Multimodal Reasoning over Professional PDF Documents (arXiv:2607.11192)'
  trust: 0.95
- url: https://github.com/surge-ai/gdp-pdf
  title: surge-ai/gdp-pdf — evaluation harness (Inspect AI)
  trust: 0.9
- url: https://huggingface.co/datasets/surgeai/GDP.pdf
  title: surgeai/GDP.pdf — dataset link given by the maker (not reachable on 2026-11-23)
  trust: 0.5
- url: https://artificialanalysis.ai/methodology/intelligence-benchmarking
  title: Artificial Analysis Intelligence Benchmarking Methodology (GDP.pdf)
  trust: 0.9
related:
- leaderboard/artificial-analysis
---

## What It Tests

Whether a model can find and use **decisive evidence in a long professional PDF**.

- **Eleven capabilities** in three tiers — among them text extraction and grounding, table and chart comprehension, cross-referencing, spatial reasoning and **abstention** (declining when the document does not support an answer).
- **Ten fields** — questions written by working professionals.
- **Hard by selection** — kept only if at least two frontier models failed it in a way that mattered.

## How It Scores

Each item has a **rubric of atomic criteria**: small yes/no checks a judge model applies one at a time.

- **Strict (all-pass)** — the item counts only if every criterion passes.
- **Graded (mean criteria)** — the share of criteria passed, averaged over items.
- **Artificial Analysis** — All-pass over 500 attempts as headline, Mean Pass as secondary.

## Format

One question, one long PDF, one free-form answer.

- **Size** — 100 items; Artificial Analysis counts **4,592 pages** and **1,275 criteria**.
- **Common failures in the paper** — misaligned tables, misread charts, skipped footnotes and exclusions, miscounted floor-plan symbols, scan noise, and amendments that supersede earlier text.
- **Harness** — `surge-ai/gdp-pdf` on GitHub runs the benchmark with Inspect AI and supports repeated attempts.

## Limitations

- **Selection effect.** Items were chosen because frontier models failed them.
- **Delivery matters.** Raw PDF versus extracted text with page images changes results.
- **Judge-specific.** Surge's and Artificial Analysis' scores are not comparable.
- **Data access unconfirmed.** The linked Hugging Face dataset returned an authorisation error on 2026-11-23.

## Example

No item is quoted, because the dataset could not be reached and the public repository holds only a synthetic placeholder task. As the paper describes it, an item pairs a **question a professional would ask** with a specific PDF, such as a lease or datasheet. Its rubric lists atomic checks, for example using the right figure, honouring a footnote exclusion or declining when the document does not support an answer. The answer passes strictly only if every criterion passes.

## How To Run It

The maker publishes an open harness built on **Inspect AI**; the 100 scored items are not publicly reachable.

- **Run guide** — [surge-ai/gdp-pdf README](https://github.com/surge-ai/gdp-pdf): setup with `uv`, a single-task smoke test, a full run with 5 attempts per task, and where results land.
- **Leaderboard** — [Surge AI GDP.pdf page](https://surgehq.ai/benchmarks/gdp-pdf): the maker's published scores.
- **Paper** — [arXiv 2607.11192](https://arxiv.org/abs/2607.11192): method, taxonomy and the repository and dataset links.
