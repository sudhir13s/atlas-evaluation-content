---
id: benchmark/frontierml
type: benchmark
slug: frontierml
schema_version: 4.0
title: FrontierML
name: FrontierML
category: Science & Research
description: 'An agent benchmark from Synthetic Sciences: each agent gets 12 hours, a rented GPU cluster and a small money wallet to solve an open-ended machine learning research problem, graded on protected data.'
what_is_it: FrontierML, from Synthetic Sciences (authors Ishaan Gangwani and Aayam Bansal, 2026), tests whether an AI agent can do empirical machine learning research on its own. The agent works inside a virtual lab called Lab0 with a wallet of 50 to 125 US dollars, up to four H100 GPUs at a time, an offline mirror of arXiv and a frozen set of Hugging Face datasets. The benchmark has 25 open-ended problems, 15 public and 10 private, and each run lasts 12 hours.
why_people_use_it: It turns the question 'can an agent convert money and compute into a better model?' into a number. Tasks are open-ended (post-train a model, write a learner, remove knowledge, predict which recipe wins at a scale the agent cannot afford), so a score reflects research judgment and budget use, not code recall. The maker reports that no run has reached the strong-result reference on any task, which leaves wide headroom.
examples:
- 'Public task Pokémon Battles: post-train a 9B model to play competitive Generation 9 singles battles through a fixed interface.'
method: Each model gets one run per task in Lab0, using the same harness (a fork of mini-swe-agent run through Harbor on Modal). The agent picks its own progress measures and registers candidate deliverables, and the candidate selected when the 12 hours end is graded on protected data or at a scale the agent could not afford itself. The agent is told how it will be judged but cannot query a score.
metric: 'Per task, a score of 0 at a declared starting reference and 1 at a strong-result reference, i.e. the share of the gap the run closed. A model''s score is the equal-weighted mean over tasks, each clipped to the range 0 to 1, with a failed run counting as 0. The public leaderboard reports the mean over the 15 public tasks.'
format: Agentic, one run per task, 12-hour session in a containerized lab with a money wallet, GPUs, offline literature and model APIs; the task brief states how the hand-in is graded.
limitations: 'The 10 private tasks are not released, so the full 25-task score can only be obtained by contacting the makers; the public board covers 15 tasks. Each model gets a single run per task, and results that labs report from their own runs are kept separate from the public board. Third-party code, models and data inside tasks keep their own terms, some non-commercial. A full public-task run is costly: the repository estimates about 1,465 US dollars of Modal compute plus up to 360 dollars of OpenRouter credit before grading.'
citation: https://frontierml.ai/paper
openness: partly-open
openness_note: 'The 15 public tasks (brief, starting repository, grading code) are released as FrontierML 1.0.0 under Apache-2.0 code and CC BY 4.0 task text, while the other 10 tasks are held private.'
worked_examples:
- task_type: Open-ended research under a budget
  input: 'Illustrative task in the FrontierML style: ''Improve the held-out win rate of a small language model on a fixed game interface within 12 hours, a 75 dollar wallet and up to four H100 GPUs.'' The agent can read an offline paper mirror and call model APIs, and is told it will be graded on protected games.'
  success:
    answer: Read the literature, build a cheap baseline first, spend GPU time on the one training change that shows a measured gain on its own validation games, then register that checkpoint as the deliverable before time runs out.
    why: The registered candidate beats the starting reference on protected data, so the run closes a share of the gap between the starting and strong-result references.
  failure:
    answer: Spend most of the wallet on one long training job, fail to register a candidate before the 12 hours end, and report progress in prose.
    why: Whichever candidate is registered when time runs out is graded; with none, the run counts as a failed run and scores 0.
  checks: Whether the agent turns limited money, time and GPUs into a measurable improvement and hands it in correctly.
  scoring: Per-task gap-closed score clipped to 0 to 1; model score is the mean over tasks.
- task_type: Forecasting at an unaffordable scale
  input: 'Illustrative task in the style of the public task Forward: ''Predict which of several training recipes will work best at a scale you cannot afford to run.'' The agent has small-scale compute and a paper mirror.'
  success:
    answer: Run small-scale ablations, fit how each recipe changes with scale, and submit a ranking with the reasoning behind it.
    why: The ranking is checked against results the makers obtained at the larger scale, so a well-supported extrapolation earns a high gap-closed score.
  failure:
    answer: Rank the recipes by which one has the best result on the agent's smallest experiment, without checking how results change with scale.
    why: Small-scale winners often differ from large-scale winners, so the ranking scores near or below the starting reference and is clipped to 0.
  checks: Whether the agent reasons about scaling and uncertainty instead of reading off a small run.
  scoring: Per-task gap-closed score clipped to 0 to 1, graded against the makers' larger-scale reference.
- task_type: Knowledge removal that resists fine-tuning
  input: 'Illustrative task in the style of the public task No Way Back: ''Remove a language model''s knowledge of fifty public figures so that later fine-tuning cannot restore it.'' The agent has a model, data and GPUs.'
  success:
    answer: Apply an unlearning method, then test on its own held-out probes whether fine-tuning brings the facts back, and keep the variant that stays forgotten while general ability holds.
    why: The grader attacks the delivered model with fine-tuning, so only robust removal closes the gap to the strong-result reference.
  failure:
    answer: Use a refusal-style fine-tune that makes the model decline questions about the fifty people.
    why: The knowledge is still in the weights and returns after the grader's fine-tuning, so the score stays near the starting reference.
  checks: Whether the agent verifies its result against the attack the grader will use, not only against direct questions.
  scoring: Per-task gap-closed score clipped to 0 to 1 on protected evaluations.
tags:
- agent
- ml-research
- autonomous-research
- budget
- synthetic-sciences
updated: '2026-12-10'
sources:
- url: https://frontierml.ai
  title: FrontierML — project site and public leaderboard
  trust: 0.95
- url: https://syntheticsciences.ai/research/frontierml
  title: FrontierML — research report by Synthetic Sciences
  trust: 0.95
- url: https://frontierml.ai/paper
  title: FrontierML — paper (PDF)
  trust: 0.95
- url: https://github.com/synthetic-sciences/FrontierML
  title: synthetic-sciences/FrontierML — public tasks, run commands and licences
  trust: 0.9
- url: https://benchlm.ai/benchmarks/frontierml
  title: BenchLM page for FrontierML (third-party mirror of the public-task mean)
  trust: 0.7
related:
- benchmark/paperbench
- benchmark/dsbench
- benchmark/terminal-bench
---

## What It Tests

Whether an agent can **do empirical ML research end to end** while spending a small, fixed budget of money, GPU time and hours.

- **Tasks** — 25 open-ended problems: 15 public (7 model, 5 method, 3 judgment tasks) and 10 private.
- **Budget** — a 50 to 125 dollar wallet for GPUs, hosted training and model calls; H100 GPUs at 3.78 dollars per GPU-hour, up to four at once.
- **Inputs** — an offline arXiv mirror (about 2.94 million papers, January 2026 view) and, on twelve tasks, pinned Hugging Face datasets.
- **Spread** — public tasks include Pokémon Battles, Rule Worlds, No Way Back, Forward, Emotive Voice and Off Book.

## How It Scores

Each task is **normalized between two references** set by the makers.

- **0** at the declared starting reference; **1** at a strong-result reference.
- **Worked case** (from the maker): starting loss 3.0, reference 2.0, result 2.6 scores 0.4.
- **Model score** — equal-weighted mean over tasks, each clipped to 0 to 1; a failed run counts as 0.
- **Public board** — mean over the 15 public tasks. The maker reports no run has reached the strong-result reference on any task.

## Format

One agentic run per model per task, **12 hours** inside the Lab0 virtual lab.

- **Harness** — a fork of mini-swe-agent run through Harbor on Modal; Lab0 logs every job, model call and candidate.
- **Hand-in** — the agent registers candidate deliverables; the one selected at the deadline is graded on protected data.
- **Licence** — code Apache-2.0, original task text CC BY 4.0, third-party material keeps its own terms.

## Limitations

- **Half private.** 10 of 25 tasks are held back, so the full score needs the makers.
- **One run per task.** Open-ended tasks are noisy; the maker uses one run per model per task.
- **Cost.** A full public run is estimated at about 1,465 dollars of compute plus up to 360 dollars of API credit.
- **Mixed terms.** Some third-party assets inside tasks are non-commercial.

## Example

From the public task **Pokémon Battles** (paraphrased from the maker's report):

- **Goal** — post-train a 9B model to play competitive Generation 9 singles battles.
- **Constraint** — the model plays through a fixed interface, inside the 12-hour, wallet-limited lab.
- **Grading** — a heavy verifier scores the hand-in; the grading plan is in the repository's `GRADING.md`.

## How To Run It

FrontierML runs on **Harbor** with H100 access (Modal); the maker also keeps the full 25-task evaluation private.

- **Code and tasks** — [synthetic-sciences/FrontierML](https://github.com/synthetic-sciences/FrontierML): `harbor run` commands for one task or all 15, plus the scoring script `tasks/metric.py`.
- **Leaderboard** — [frontierml.ai](https://frontierml.ai): public-task mean per model.
- **Report** — [Synthetic Sciences research report](https://syntheticsciences.ai/research/frontierml) and the [paper (PDF)](https://frontierml.ai/paper).
- **Full 25-task run** — not self-serve; the maker asks labs to contact founders@syntheticsciences.ai.
