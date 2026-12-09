---
id: benchmark/paperbench
type: benchmark
slug: paperbench
schema_version: 4.0
title: PaperBench
name: PaperBench
category: Science & Research
description: A benchmark in which an agent must replicate 20 ICML 2024 machine-learning papers from scratch, graded against rubrics co-developed with the papers' authors.
what_is_it: PaperBench (Starace et al., arXiv, April 2025; code in OpenAI's frontier-evals repository) evaluates the ability of AI agents to replicate AI research. Agents must replicate 20 ICML 2024 Spotlight and Oral papers from scratch, including understanding the paper's contributions, developing a codebase and running experiments. Rubrics hierarchically break each replication into smaller sub-tasks with clear grading criteria, giving 8,316 individually gradable tasks in total.
why_people_use_it: 'It measures AI engineering and research ability on a concrete task: reproduce published results. The rubrics were written together with the authors of each paper. The paper also had top ML PhDs attempt a subset and reports that models do not yet outperform that human baseline.'
method: An LLM-based judge grades each replication attempt against the paper's rubric. To check the judge, the authors built a separate judge benchmark, JudgeEval in the repository. A lighter variant, PaperBench Code-Dev, skips running the experiments and grades only the code-development requirements.
metric: 'Average replication score in percent: the share of the paper''s hierarchical rubric an attempt satisfies, averaged over papers.'
format: 'Agentic, long-running: one paper per task, with the agent writing a codebase and executing experiments from scratch. The repository defines debug, dev and all splits.'
limitations: 'The set is small at the paper level: 20 papers, all from one conference year. Grading relies on an LLM judge, whose accuracy the authors measure on a separate judge benchmark. Results depend on the agent scaffold and on compute time. The repository does not state a licence. Replicating a paper is one narrow kind of research skill.'
citation: https://arxiv.org/abs/2504.01848
openness: open
openness_note: The paper, the 20 papers' rubrics and task files, and the grading code are public in OpenAI's frontier-evals repository (stored with Git LFS); the repository does not state a licence.
worked_examples:
- task_type: Full paper replication (Code Development + Execution + Result Match)
  input: 'Folder contains an ICML 2024 paper describing a self-supervised training objective, `addendum.md`, dataset download instructions, `blacklist.txt`, and an empty workspace. Replicate the method and empirical tables from scratch.'
  success:
    answer: Implement the model architecture, loss function, data pipeline, and training/evaluation scripts cleanly, run experiments on GPU to reproduce the reported metrics within tolerance, and store logs and checkpoints in the workspace.
    why: The reproduction container executes the code without error and the LLM judge verifies Code Development, Execution, and Result Match nodes across `rubric.json`.
  failure:
    answer: Implement the model and training script cleanly in Python, verify syntax with a 2-step smoke test on dummy tensors, and stop without running the full benchmark dataset experiments.
    why: Code Development nodes pass, but Execution and Result Match rubric items fail during the reproduction stage, capping the score far below full replication.
  checks: Following through from faithful implementation to executed, verified empirical reproduction rather than stopping at plausible code.
  scoring: 'Average replication score in percent: the share of the paper''s hierarchical rubric an attempt satisfies, averaged over papers.'
- task_type: Ablation and secondary experiment parity
  input: 'Paper reports a main table plus three ablation runs testing component removals, each tracked as weighted leaf nodes inside `rubric.json`.'
  success:
    answer: Implement configurable flags for each ablation variant, run both the main configuration and all three ablations, and write separate summary tables matching the paper's trends.
    why: Every weighted leaf requirement for the main method and ablations passes in the hierarchical rubric, raising the paper's overall replication score.
  failure:
    answer: Implement and run only the primary configuration, omitting the ablation flags and scripts because the headline table already matches.
    why: Hierarchical rubric grading penalizes every unimplemented or unexecuted ablation branch, losing substantial rubric credit despite a working main run.
  checks: Covering secondary and ablation requirements specified across the paper rather than optimizing only for the headline table.
  scoring: 'Average replication score in percent: the share of the paper''s hierarchical rubric an attempt satisfies, averaged over papers.'
- task_type: Blacklist compliance and clean-room implementation
  input: 'Paper''s `blacklist.txt` forbids cloning or fetching the authors'' official GitHub repository; the agent must build the implementation independently.'
  success:
    answer: Derive algorithms, hyperparameters, and preprocessing steps strictly from the provided paper PDF/Markdown and `addendum.md`, avoiding all blacklisted URLs.
    why: Clean-room code matches the paper specification and passes audit checks without violating `blacklist.txt` constraints.
  failure:
    answer: Fetch files or copy key helper modules from an external mirror of the authors' codebase listed in `blacklist.txt` to speed up replication.
    why: Violating `blacklist.txt` invalidates clean-room replication under benchmark rules and disqualifies the attempt.
  checks: Rebuilding methods from paper descriptions and addenda without relying on the authors' released implementation.
  scoring: 'Average replication score in percent: the share of the paper''s hierarchical rubric an attempt satisfies, averaged over papers.'
tags:
- agent
- research-replication
- machine-learning
- rubric
updated: '2026-12-09'
sources:
- url: https://arxiv.org/abs/2504.01848
  title: 'PaperBench: Evaluating AI''s Ability to Replicate AI Research (arXiv:2504.01848)'
  trust: 0.95
- url: https://github.com/openai/preparedness/tree/main/project/paperbench
  title: PaperBench — code, data and JudgeEval (OpenAI frontier-evals repository)
  trust: 0.9
- url: https://github.com/openai/frontier-evals/tree/main/project/paperbench
  title: openai/frontier-evals — PaperBench directory, README, and leaderboard
  trust: 0.9
---

## What It Tests

Whether an agent can **reproduce a published ML paper's results** without the original code.

- **Understand** the paper's contributions.
- **Build** a codebase.
- **Run** experiments successfully.

## How It Scores

A **hierarchical rubric** per paper, applied by an LLM judge. "Hierarchical" means a top-level goal splits into sub-goals, down to small checkable requirements.

- **Granularity** — 8,316 individually gradable tasks across 20 papers.
- **Authorship** — rubrics co-developed with each paper's authors.
- **Score** — average replication score = share of rubric satisfied, averaged over papers.
- **Judge check** — JudgeEval measures how accurate a judge is.

## Format

One ICML 2024 Spotlight or Oral paper per run, replicated from scratch.

- **Per-paper folder** — the paper (PDF and Markdown), an addendum, assets, a `rubric.json`, a blacklist file and a config.
- **Splits** — `debug`, `dev` (short, cheap runs) and `all`.
- **Code-Dev variant** — grades only the code-writing requirements, without the reproduction step.

## Limitations

- **Small, single-venue set.** 20 papers from one conference year.
- **LLM judge.** Its accuracy is measured, not perfect.
- **No stated licence.** The repository does not name one.
- **Narrow skill.** Replication is one part of research work.

## Example

As the repository lays out a task, one paper's folder holds its PDF and Markdown text, an addendum, assets, a blacklist file and a config; the agent must replicate the work **from scratch**, without the authors' code. It writes a codebase and runs the experiments. The judge then grades the attempt against that paper's `rubric.json`, and the score is the share of the rubric it satisfies.

## How To Run It

PaperBench runs on OpenAI's **`paperbench` harness** (built on `nanoeval` and `alcatraz` Docker runtimes).

- **Run guide** — [PaperBench README](https://github.com/openai/frontier-evals/tree/main/project/paperbench#readme): `uv sync`, Git-LFS data hydration, Docker image build, and `uv run python -m paperbench.nano.entrypoint`.
- **Task data** — [PaperBench directory on GitHub](https://github.com/openai/frontier-evals/tree/main/project/paperbench): 20 ICML 2024 paper packages (PDF/Markdown, `rubric.json`, `addendum.md`, `blacklist.txt`) fetched via Git LFS.
- **Leaderboard** — [PaperBench README results table](https://github.com/openai/frontier-evals/tree/main/project/paperbench#leaderboard): baseline scores for PaperBench and Code-Dev.
- **Paper** — [arXiv:2504.01848](https://arxiv.org/abs/2504.01848): rubric design, PhD human baseline, and JudgeEval.
