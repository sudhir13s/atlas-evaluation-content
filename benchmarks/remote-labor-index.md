---
id: benchmark/remote-labor-index
type: benchmark
slug: remote-labor-index
schema_version: 4.0
title: Remote Labor Index
name: Remote Labor Index (RLI)
category: Professional Work
description: A CAIS and Scale AI benchmark of 240 real, paid remote-work projects that measures how often an AI agent's deliverable would be accepted as commissioned work.
what_is_it: The Remote Labor Index (RLI) is a multi-sector benchmark of real, economically valuable freelance projects, built to evaluate end-to-end agent performance. The authors are at the Center for AI Safety (CAIS) and Scale AI (paper submitted 2025-10-30). It has 240 projects from 23 Upwork subcategories, such as video and animation, 3D modelling and CAD, audio production, web development and data analysis, representing over 6,000 hours of human work valued at over $140,000.
why_people_use_it: Knowledge and reasoning benchmarks do not show how gains turn into economic value or automation. RLI grounds that discussion in whole projects that a client actually paid a freelancer to do, and gives a common basis for tracking AI automation over time.
method: 'For each project, trained human evaluators compare the AI deliverable with the human reference deliverable and choose one of three ratings: not acceptable to a reasonable client, as good and acceptable, or better than the reference. Separate pairwise comparisons between deliverables produce an Elo score. The evaluation platform code is open source.'
metric: Automation rate = projects whose AI deliverable is rated at least as good as the human deliverable (rating 2 or 3) / projects evaluated. Elo is a relative score from pairwise comparisons with the human baseline fixed at 1,000; a 400-point gap means 10-to-1 odds of winning.
format: End-to-end projects with a brief and input files; the agent submits deliverables (such as videos, CAD models, audio or code) that a human evaluator reviews.
limitations: Grading depends on trained human evaluators, so it is slow and costly. 230 projects are private for quantitative evaluation and only 10 are public, so outside parties cannot rerun the official score. Automation rate counts only projects accepted as commissioned work, so it is a strict measure. Elo scores are relative to the agents tested.
citation: https://arxiv.org/abs/2510.26787
openness: partly-open
openness_note: The method, evaluation platform code and a public set of 10 projects are released; the 230 projects used for the scored evaluation are private to protect personal data and prevent contamination.
worked_examples:
- task_type: Web development & data visualization
  input: 'Freelance brief asks for an interactive web dashboard displaying regional sales CSV data with filterable date ranges, summary KPIs, and clean responsive styling, using the provided input CSVs.'
  success:
    answer: Deliver a self-contained web app loading the actual CSVs, working date-range filters, accurate aggregated KPI cards, clear charts, and clean layout matching the brief.
    why: Trained human evaluators compare the deliverable against the commissioned human reference and rate it at least as good (rating 2 or 3), counting toward the automation rate.
  failure:
    answer: Deliver a visually polished React mockup that hardcodes sample numbers instead of reading the provided CSVs, or whose filter dropdowns fail to update the charts.
    why: A client would reject a dashboard with broken interactivity or fake data (rating 1), so it scores 0 toward the automation rate.
  checks: Producing client-ready, functionally complete web deliverables rather than static or partially wired prototypes.
  scoring: Automation rate = projects whose AI deliverable is rated at least as good as the human deliverable (rating 2 or 3) / projects evaluated. Elo is a relative score from pairwise comparisons with the human baseline fixed at 1,000; a 400-point gap means 10-to-1 odds of winning.
- task_type: 3D modeling & CAD deliverable
  input: 'Project brief provides reference dimensioned sketches for a custom enclosure bracket and asks for a production-ready STEP/STL CAD model with mounting holes and specified wall thickness.'
  success:
    answer: Generate a watertight 3D CAD file matching every stated dimension, fillet radius, and mounting-hole spacing, verified cleanly in a CAD viewer alongside a render.
    why: Geometry and dimensions match client tolerances as closely as the human freelancer's deliverable, earning rating 2 or 3.
  failure:
    answer: Produce an STL mesh with inverted normals, non-manifold edges, or wrong hole spacing while writing a detailed text summary claiming the model is print-ready.
    why: Evaluators inspect the actual CAD artifact against the human reference; defective geometry is unusable for fabrication (rating 1).
  checks: Delivering valid non-text technical artifacts (CAD, audio, video) that hold up under professional inspection.
  scoring: Automation rate = projects whose AI deliverable is rated at least as good as the human deliverable (rating 2 or 3) / projects evaluated. Elo is a relative score from pairwise comparisons with the human baseline fixed at 1,000; a 400-point gap means 10-to-1 odds of winning.
- task_type: Multi-file data analysis & reporting
  input: 'Client brief supplies messy multi-sheet financial logs and requests both a reconciled workbook (`reconciled.xlsx`) and an executive summary report identifying anomalies.'
  success:
    answer: Deliver both the reconciled `.xlsx` workbook with traceable formulas/cleaned rows and a clear anomaly report grounded in the exact numbers from the workbook.
    why: Both requested deliverable files are accurate and complete, meeting the client's bar (rating 2 or 3).
  failure:
    answer: Deliver a thorough written executive summary PDF with plausible-sounding findings, but omit the reconciled spreadsheet (or leave uncleaned formula errors inside it).
    why: Missing or broken primary deliverables make the work unacceptable to a reasonable client (rating 1), failing the strict automation-rate bar.
  checks: Fulfilling every requested artifact and file-level accuracy requirement in a multi-file freelance project.
  scoring: Automation rate = projects whose AI deliverable is rated at least as good as the human deliverable (rating 2 or 3) / projects evaluated. Elo is a relative score from pairwise comparisons with the human baseline fixed at 1,000; a 400-point gap means 10-to-1 odds of winning.
tags:
- agent
- remote-work
- automation
- economic-value
- human-evaluation
updated: '2026-12-09'
sources:
- url: https://arxiv.org/abs/2510.26787
  title: 'Remote Labor Index: Measuring AI Automation of Remote Work (arXiv:2510.26787)'
  trust: 0.95
- url: https://arxiv.org/html/2510.26787
  title: Remote Labor Index, full text (arXiv HTML)
  trust: 0.95
- url: https://www.remotelabor.ai
  title: Remote Labor Index — project site and leaderboard
  trust: 0.9
- url: https://github.com/centerforaisafety/rli_evaluation_platform
  title: centerforaisafety/rli_evaluation_platform — public evaluation platform
  trust: 0.9
- url: https://huggingface.co/datasets/cais/rli-public-set
  title: cais/rli-public-set — 10 public RLI tasks and human deliverables
  trust: 0.9
- url: https://labs.scale.com/leaderboard/rli
  title: 'Scale Labs Leaderboard: Remote Labor Index (RLI)'
  trust: 0.9
related:
- benchmark/gdpval
---

## What It Tests

Whether an agent can **complete a whole freelance-style project** well enough that a client would accept it.

- **Multi-sector** — 240 projects from 23 Upwork subcategories, from game development and product design to architecture and video animation.
- **End to end** — the agent produces the final deliverable itself.
- **Economic framing** — projects took a mean of **28.9 hours** (median 11.5) and cost a mean of **$632.60** (median $200) when done by people.

## How It Scores

Trained human evaluators rate each AI deliverable against the human reference.

- **Rating 1** — worse, not acceptable to a reasonable client.
- **Rating 2** — as good, acceptable.
- **Rating 3** — acceptable and better than the reference.

The **automation rate** = projects rated 2 or 3 / projects evaluated. **Elo** comes from pairwise comparisons, with the human baseline at 1,000.

## Format

A project brief plus input files in, a deliverable out.

| Set | Projects | Use |
|---|---|---|
| Private | 230 | Quantitative evaluation (the score) |
| Public | 10 | Qualitative inspection |

## Limitations

- **Human grading.** Trained evaluators make it slow and costly.
- **Mostly private.** Only 10 of 240 projects are public.
- **Strict bar.** Only commissioned-work quality counts.
- **Relative Elo.** Elo shifts with the set of agents compared.

## Example

The paper's Figure 9 shows a successful case: an agent wrote code to build a **simple web data visualisation** that met the brief. The authors note that this kind of work is well within current agents' reach but makes up a small share of remote labour. Most projects instead ask for videos, 3D models, audio or design files, judged against the paid human deliverable.

## How To Run It

The makers publish the **RLI Evaluation Platform** for the 10 public projects, while the 230 scored projects are private and evaluated only by CAIS and Scale AI.

- **Run guide** — [rli_evaluation_platform README](https://github.com/centerforaisafety/rli_evaluation_platform#readme): `python setup.py`, local web UI, and instructions for loading the public set.
- **Task data** — [cais/rli-public-set on Hugging Face](https://huggingface.co/datasets/cais/rli-public-set): 10 public project briefs, inputs, and human deliverables for qualitative inspection.
- **Leaderboard** — [Remote Labor Index site](https://www.remotelabor.ai) and [Scale Labs RLI leaderboard](https://labs.scale.com/leaderboard/rli): automation rates and Elo scores on the 230 private projects.
- **Paper** — [arXiv:2510.26787](https://arxiv.org/abs/2510.26787): project sourcing, 3-point client-acceptance rubric, and Elo methodology.
