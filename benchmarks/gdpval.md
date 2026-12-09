---
id: benchmark/gdpval
type: benchmark
slug: gdpval
schema_version: 4.0
title: GDPval
name: GDPval
category: Professional Work
description: An OpenAI benchmark of real work products across 44 occupations in the top 9 industries by US GDP, graded by blind expert comparison with human deliverables.
what_is_it: GDPval, released by OpenAI on 2025-09-25 (paper by Patwardhan et al.), measures model performance on economically valuable, real-world tasks. It covers the majority of US Bureau of Labor Statistics work activities for 44 occupations in the 9 sectors that contribute most to US GDP. The full set has 1,320 tasks, 30 per occupation; a gold subset of 220 tasks, 5 per occupation, is published on Hugging Face. Every task is based on a real work product written by professionals with 14 years of experience on average.
why_people_use_it: It ties model progress to the work people are paid to do instead of exam questions. The paper says frontier performance improved roughly linearly over time and is approaching expert quality, and that more reasoning effort, task context and scaffolding each help. Artificial Analysis runs its own variant, GDPval-AA, as a standalone evaluation.
examples:
- 'From the public gold set (Accountants and Auditors): an auditor reviews a spreadsheet of Anti-Financial Crime Risk Metrics and tests its accuracy, then returns the requested deliverable.'
method: Experienced graders from the same occupations compare a model's deliverable with the one written by the task's professional, without knowing which is which, then rank them and mark the AI deliverable better than, as good as, or worse than the human one. OpenAI also built an automated grader that estimates how experts would judge a deliverable and offers it as an experimental service at evals.openai.com; OpenAI says it is not yet as reliable as expert graders.
metric: 'Share of tasks where the model''s deliverable is rated better than (win) or as good as (tie) the expert''s, from blind pairwise comparison: (wins + ties) / tasks graded. GDPval-AA reports an Elo rating instead.'
format: Open-ended professional tasks, each with a prompt and often reference files, answered with a deliverable file; graded by blind pairwise comparison with the professional's version.
limitations: Expert grading is slow and costly, and OpenAI says its automated grader is not yet as reliable as expert graders. Only the 220-task gold set is public, so outside results use that subset, not the 1,320-task full set. OpenAI describes an internal GDPval v2 for long-horizon workflows, and Artificial Analysis' GDPval-AA v2.1 is its own pairwise-Elo variant on 220 tasks, so numbers from different versions and graders are not comparable. Tasks are one-shot deliverables, not whole jobs.
citation: https://arxiv.org/abs/2510.04374
openness: partly-open
openness_note: The method and a 220-task gold subset (prompts, reference files, expert deliverables and rubrics) are public on Hugging Face; the rest of the 1,320-task full set is not published.
worked_examples:
- task_type: Spreadsheet analysis deliverable (financial operations)
  input: 'Prompt: you are a financial analyst; the attached workbook lists a quarter of regional sales and costs. Build a summary workbook with margin by region, flag any region whose margin fell more than 5 points quarter on quarter, and add a one-paragraph note for the manager. Reference file: the quarterly workbook.'
  success:
    answer: Returns a workbook with correct margin formulas per region, a clearly marked flag column that matches the 5-point rule, and a short note naming the flagged regions and the likely driver.
    why: A blind expert comparing it with the professional's file finds the numbers right and the deliverable usable as is, so it is rated as good as or better than the human version.
  failure:
    answer: Returns a tidy workbook where margin is computed from revenue and total cost including a region's one-off charge, with no flag column and a note that restates the table.
    why: The figures look polished but miss the requested flag logic and mislead on the margin, so the expert rates it worse than the professional's deliverable.
  checks: Whether the model follows every instruction in the prompt and produces a correct, directly usable work file.
  scoring: 'Win-or-tie rate: share of tasks where the model''s deliverable is rated better than or as good as the professional''s in blind pairwise comparison.'
- task_type: Written professional document (legal)
  input: 'Prompt: you are a paralegal; draft a two-page client memo explaining whether a commercial tenant can end a lease early under the attached clause excerpts, with the key risks. Reference files: the lease excerpts.'
  success:
    answer: Delivers a memo that quotes the relevant termination and notice clauses, states the answer with its conditions, lists the main risks in order, and keeps to two pages in a client-friendly tone.
    why: The grader sees the same legal reading and structure a professional would produce, in the requested length, and rates it equal to or better than the human memo.
  failure:
    answer: Delivers a confident general explanation of early termination law without tying any conclusion to the attached clauses, and runs to four pages.
    why: It ignores the task's own reference material and the length limit, so a legal expert marks it worse than the professional's version.
  checks: Whether the model grounds the work in the supplied documents and meets the format the client asked for.
  scoring: 'Win-or-tie rate: share of tasks where the model''s deliverable is rated better than or as good as the professional''s in blind pairwise comparison.'
- task_type: Presentation deliverable (healthcare administration)
  input: 'Prompt: you are a clinic operations manager; prepare a five-slide deck for staff on the new patient check-in workflow described in the attached memo, including one slide of common questions. Reference file: the workflow memo.'
  success:
    answer: Produces five readable slides that follow the memo's steps in order, put the questions on a single slide, and use consistent layout without dense text.
    why: A blind expert finds it accurate to the memo and ready to present, so it ties with or beats the professional's deck.
  failure:
    answer: Produces a deck with seven slides, copies long paragraphs of the memo onto slides, and leaves out the common-questions slide.
    why: It breaks the explicit slide count and content requests and is hard to present, so the expert rates it worse than the human version.
  checks: Whether the model meets explicit format requirements and turns source material into a presentable file.
  scoring: 'Win-or-tie rate: share of tasks where the model''s deliverable is rated better than or as good as the professional''s in blind pairwise comparison.'
tags:
- agent
- knowledge-work
- occupations
- economic-value
- openai
updated: '2026-12-09'
sources:
- url: https://arxiv.org/abs/2510.04374
  title: 'GDPval: Evaluating AI Model Performance on Real-World Economically Valuable Tasks (arXiv:2510.04374)'
  trust: 0.95
- url: https://openai.com/index/gdpval
  title: Measuring the performance of our models on real-world tasks (OpenAI, 2025-09-25)
  trust: 0.95
- url: https://huggingface.co/datasets/openai/gdpval
  title: openai/gdpval — gold subset on Hugging Face (220 tasks)
  trust: 0.9
- url: https://artificialanalysis.ai/methodology/intelligence-benchmarking
  title: Artificial Analysis Intelligence Benchmarking Methodology (GDPval-AA)
  trust: 0.85
- url: https://openai.com/index/introducing-gpt-6-2-astra-sol
  title: Introducing GPT-6.2 Astra and Sol (OpenAI, mentions internal GDPval v2)
  trust: 0.9
related:
- benchmark/remote-labor-index
- leaderboard/artificial-analysis
---

## What It Tests

Whether a model can produce **work a professional would accept** in real occupations.

- **Breadth** — 44 occupations across the top 9 US sectors by GDP contribution, such as accountants, lawyers, registered nurses and mechanical engineers.
- **Real work products** — each task is based on something a professional actually produced.
- **Experienced authors** — task writers average **14 years** in their field.

## How It Scores

**Blind expert comparison** against the professional's deliverable. "Blind" means the grader does not know which file the model wrote.

- **Verdicts** — the AI deliverable is better than, as good as, or worse than the expert's.
- **Headline** — **win-or-tie rate** = (wins + ties) / tasks graded.
- **Automated grader** — experimental, offered by OpenAI at evals.openai.com, and not a replacement for expert graders.

## Format

| Set | Tasks | Per occupation | Public? |
|---|---|---|---|
| Full set | 1,320 | 30 | No |
| Gold subset | 220 | 5 | Yes, on Hugging Face |

- **Gold-set rows** — each carries the sector, occupation, prompt, reference files, the expert's deliverable files and a scoring rubric.
- **Content note** — the dataset card warns that some tasks keep mature themes because they reflect real occupational work.

## Limitations

- **Partly open.** Only the 220-task gold set is public; the full 1,320 tasks are not.
- **Expert grading is slow.** The automated grader is not yet as reliable as experts.
- **Versions.** GDPval v2 (OpenAI-internal) and GDPval-AA v2.1 (Artificial Analysis) are separate setups; do not mix their numbers.
- **One-shot.** A task is a single deliverable, not a whole job.

## Example

From the public gold set on the Hugging Face dataset card (sector: Professional, Scientific, and Technical Services; occupation: **Accountants and Auditors**):

- **Prompt opening** — "You are an auditor and as part of an audit engagement, you are tasked with reviewing and testing the accuracy" of a spreadsheet of Anti-Financial Crime Risk Metrics.
- **Inputs** — the reference spreadsheet attached to the task.
- **Grading** — an expert compares the model's file with the professional's file, blind, and the row's rubric lists point-scored checks.

## How To Run It

The maker publishes the gold-subset data and an experimental grading service, with no single runner.

- **Run guide** — [OpenAI announcement](https://openai.com/index/gdpval): describes the automated grader offered at evals.openai.com, which OpenAI says is not yet as reliable as expert graders.
- **Task data** — [openai/gdpval on Hugging Face](https://huggingface.co/datasets/openai/gdpval): the 220-task gold set with prompts, reference files and rubric columns.
- **Paper** — [arXiv 2510.04374](https://arxiv.org/abs/2510.04374): method, and the public automated grading service.
