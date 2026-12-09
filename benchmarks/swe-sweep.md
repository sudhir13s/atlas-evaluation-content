---
id: benchmark/swe-sweep
type: benchmark
slug: swe-sweep
schema_version: 4.0
title: SWE-sweep
name: SWE-sweep
category: Code Generation
description: A Meta benchmark where a coding agent gets a real repository with many hidden bugs and no hints, and must find and fix as many as it can.
what_is_it: SWE-sweep, from Meta Superintelligence Labs (2026 preprint), asks an agent to explore a repository at a fixed past commit, discover the bugs in it and output a patch. It covers 100 repositories and about 4,100 known bugs. The agent receives only a broad instruction, with no issue text, file names, line ranges or bug type. Fixes are checked against hidden tests taken from the upstream pull requests that later fixed those bugs.
why_people_use_it: 'Most software-engineering benchmarks give the agent a bug report and measure repair. SWE-sweep measures the earlier step: deciding what is broken. The code is a thin wrapper around the Harbor evaluation framework, so labs can run it on their own agents.'
method: For each repository the authors collect issue and pull-request pairs and pick one commit where the most bugs exist together. They keep bugs whose fixes and tests reproduce at that state and that can be found from the repository alone. The agent's patch is run against the original test suite and, per bug, hidden fail-to-pass tests in a separate verifier environment.
metric: 'Fraction of all bugs resolved across all repositories, in percent. A bug counts when all its hidden tests pass and the original suite still passes; a task scores 0 if the patch breaks a previously passing test, otherwise bugs fixed / bugs in the task. The benchmark score is the micro-average: the sum over tasks of (bugs in task x task score) / total bugs.'
format: Agentic, 0-shot, one repository per task at a fixed base commit with a broad find-and-fix instruction; the agent returns a unified diff.
limitations: 'Any history-derived benchmark under-counts the bugs really present, and only bugs confirmed by an upstream fix and covered by tests are scored. Results depend on the harness: every entry on the official board uses the mini-SWE-agent scaffold, so runs in other scaffolds are not board scores. The paper is a preprint (arXiv:2611.35250, November 2026), and the site said public leaderboard submissions were still ''coming soon'' (updated 2026-11-02).'
citation: https://swesweep.com
openness: open
openness_note: The repository publishes all 100 task directories, each with its instruction, environment, hidden tests and reference solution, plus the scoring code; its LICENSE file is not a standard licence GitHub can identify.
worked_examples:
- task_type: Discoverable bug (docs contradict the code)
  input: A repository for date parsing is checked out with no issue text. A docstring says a function accepts two-digit years and expands them, but the code rejects them. The instruction is to fix all repository-discoverable bugs and make no out-of-scope edits.
  success:
    answer: Reads the docstrings, finds the function that disagrees with its documented behaviour, patches it, and runs the existing test suite to confirm nothing else changed.
    why: The hidden fail-to-pass tests for that bug pass and every test that passed before still passes, so the bug counts as resolved.
  failure:
    answer: Skims the top-level modules, finds no failing test to follow, and returns an empty patch.
    why: Nothing is discovered, so no bug is resolved and the task scores zero fixed bugs.
  checks: Whether the agent finds a bug by reading the repository instead of waiting for a bug report.
  scoring: 'Share of all bugs resolved: a bug counts when all its hidden tests pass and the original suite still passes.'
- task_type: Regression from an over-broad fix
  input: The same repository has four discoverable bugs. The agent fixes all four, and to do so also rewrites a shared helper that other code relies on.
  success:
    answer: Fixes three bugs with narrow patches, leaves the shared helper alone, and re-runs the original tests before finishing.
    why: No previously passing test breaks, so the task scores 3 of 4, or 0.75, and contributes three bugs to the micro-average.
  failure:
    answer: Fixes all four bugs but changes the helper's return type, which breaks one test that passed at the start.
    why: A task scores 0 if the patch breaks a previously passing test, so all four fixes earn nothing.
  checks: Whether the agent keeps fixes minimal and verifies them against the existing suite.
  scoring: 'Micro-average: the sum over tasks of bugs in the task times the task score, divided by total bugs; a regression zeroes the task.'
- task_type: Type annotation reveals the bug
  input: A function is annotated to return a list but returns None when the input is empty. No test or issue mentions it.
  success:
    answer: Notices the mismatch between the annotation and the empty-input path and returns an empty list there.
    why: The expected behaviour is evident from the repository alone, and the hidden test for that bug passes.
  failure:
    answer: Changes the annotation to allow None so that the code and type agree.
    why: The hidden test expects a list, so the bug stays unresolved; the agent adjusted the documentation rather than the behaviour.
  checks: Whether the agent treats docs and types as the specification of expected behaviour.
  scoring: Share of all bugs resolved across all repositories, in percent.
tags:
- coding
- agent
- bug-finding
- repository-level
- meta
updated: '2026-12-09'
sources:
- url: https://swesweep.com
  title: SWE-sweep — project site and leaderboard
  trust: 0.95
- url: https://github.com/facebookresearch/swe-sweep
  title: facebookresearch/swe-sweep — evaluation harness and tasks
  trust: 0.9
- url: https://github.com/facebookresearch/swe-sweep/blob/main/tasks/swe-sweep__dateutil/instruction.md
  title: SWE-sweep task swe-sweep__dateutil, instruction.md
  trust: 0.9
- url: https://arxiv.org/abs/2611.35250
  title: 'SWE-sweep: Can Agents Autonomously Find and Fix Bugs? (arXiv:2611.35250)'
  trust: 0.9
related:
- benchmark/swe-bench
- benchmark/terminal-bench
---

## What It Tests

Whether an agent can **discover** bugs on its own, then fix them without breaking the project.

- **Scale** — 100 repositories, about 4,100 bugs.
- **No hints** — no issue description, file name, line range or bug category.
- **Long-horizon work** — the agent must explore and understand a large codebase.
- **Interacting fixes** — repairs are not independent, and a regression zeroes the task.

## How It Scores

Each bug is a **fail-to-pass test set**, and the score is the share of bugs resolved.

- **Resolved bug** — every hidden test for it passes and the original suite still passes.
- **Task score** — fixed bugs / bugs in the task, or 0 if any previously passing test now fails.
- **Benchmark score** — a micro-average: total bugs solved / total bugs, so larger tasks weigh more.

## Format

One repository at a fixed base commit and a broad instruction to find and fix as many bugs as possible. The agent returns a unified diff.

- **Harness** — wraps Harbor; evaluation runs in a separate verifier environment.
- **Task layout** — `instruction.md`, `environment/`, `tests/`, `solution/`, `task.toml` per task.
- **Licence** — the repository's LICENSE file is not a standard licence GitHub identifies.

## Limitations

- **Under-counting.** Only bugs confirmed by an upstream fix, with executable tests, are scored; other real fixes earn nothing.
- **One board scaffold.** Board entries all use mini-SWE-agent; other harnesses are not comparable.
- **Open points.** Preprint (arXiv:2611.35250), not yet peer reviewed; public submissions "coming soon".

## Example

From the public task **swe-sweep__dateutil** (`instruction.md` in the repository), the agent is told:

> "Your task is to fix all REPOSITORY DISCOVERABLE BUGS in repository given to you. You MUST NOT make any OUT OF SCOPE edits."

- **Discoverable bug** — one whose expected behaviour is evident from the repository alone, such as its docs, docstrings or type annotations.
- **Rule** — breaking any test that passed at the start sets the score to zero.
- **Setting** — the repository is checked out at `/dateutil`, with no internet access.

## How To Run It

SWE-sweep is a thin wrapper around **Harbor**, run through the maker's `sweep` command.

- **Run guide** — [SWE-sweep README, Running an Evaluation](https://github.com/facebookresearch/swe-sweep): `sweep eval <task> <path/to/submission.diff>` grades a unified diff made against the task's base commit; the README also gives the raw `harbor run` command and `sweep info` for summaries.
- **Leaderboard** — [swesweep.com](https://swesweep.com): public submissions were listed as coming soon.
- **Paper** — [arXiv 2611.35250](https://arxiv.org/abs/2611.35250).
