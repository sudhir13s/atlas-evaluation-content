---
id: benchmark/programbench
type: benchmark
slug: programbench
schema_version: 4.0
title: ProgramBench
name: ProgramBench
category: Code Generation
description: A benchmark from Meta, Stanford, and Harvard where a coding agent receives only a compiled executable and its documentation, and must rebuild the entire program from scratch.
what_is_it: ProgramBench, introduced in May 2026 (arXiv:2605.03546) by researchers from Meta FAIR, Meta TBD, Stanford University, and Harvard University (listed on the site as Meta Superintelligence Labs, Stanford, and Harvard), tests whether agents can architect and build full software projects from scratch. It spans 200 open-source programs ranging from small command-line tools to FFmpeg, SQLite, and the PHP interpreter. The agent gets only an execute-only reference binary and stripped usage documentation, with no source code or internet access, and must implement a matching replacement in any language.
why_people_use_it: Most software-engineering benchmarks ask for a small patch or supply a code skeleton, hiding architectural choices. ProgramBench removes all scaffolding so agents must choose the language, module layout, and data structures while probing an opaque binary to uncover its exact behavior. Initial paper results on 9 language models showed 0% resolved, and even by October 2026 the top public leaderboard score reached 18.5%, giving substantial headroom.
method: Each task runs inside a no-internet ubuntu:22.04 (linux/amd64) Docker container holding the execute-only reference `./executable`, usage docs with source details stripped, and required test assets. The agent explores the binary through normal CLI or terminal interaction, writes an independent codebase in any Turing-complete language, and supplies a `./compile.sh` build script. Evaluation extracts the submitted `.tar.gz` codebase, builds it without internet, and runs hidden pytest behavioral suites (harvested repo tests plus coverage-guided agent-generated tests) checking stdout, stderr, exit codes, and filesystem side effects.
metric: 'Primary metric: % Resolved, the share of the 200 tasks where the rebuilt executable passes every hidden behavioral test without cheating flags. The paper also reports % Tests Passed per task for partial progress, and the public leaderboard adds Almost (tasks passing >= 95% of behavioral tests) alongside average API cost per task.'
format: Agentic, 0-shot, from-scratch codebase synthesis inside a no-internet Docker container; the agent submits a full source archive with a `./compile.sh` build script.
limitations: 'Finite behavioral test suites under-approximate the full specification, so passing is a lower bound on correctness and solutions may still diverge on untested inputs. Tests check input-output equivalence only and ignore speed, memory usage, and disk footprint. Partial pass rates do not reliably measure working functionality, since a single failure can reflect a core flaw. Task images target linux/amd64 only, and paper baselines and board entries all use mini-SWE-agent, coupling scores to that scaffold.'
citation: https://arxiv.org/abs/2605.03546
openness: open
openness_note: The evaluation harness in facebookresearch/ProgramBench and the hidden behavioral test blobs in programbench/ProgramBench-Tests on Hugging Face are both public under the MIT license, alongside public linux/amd64 task images.
tags:
- coding
- agent
- software-engineering
- from-scratch
- meta
updated: '2026-12-09'
sources:
- url: https://arxiv.org/abs/2605.03546
  title: 'ProgramBench: Can Language Models Rebuild Programs From Scratch? (arXiv:2605.03546)'
  trust: 0.95
- url: https://arxiv.org/html/2605.03546v1
  title: ProgramBench paper, full text (arXiv HTML)
  trust: 0.95
- url: https://programbench.com
  title: ProgramBench — project site and leaderboard
  trust: 0.95
- url: https://github.com/facebookresearch/ProgramBench
  title: facebookresearch/ProgramBench — official repository and evaluation harness
  trust: 0.9
- url: https://huggingface.co/datasets/programbench/ProgramBench-Tests
  title: programbench/ProgramBench-Tests — Hugging Face behavioral test dataset
  trust: 0.9
- url: https://mini-swe-agent.com/latest/usage/programbench/
  title: mini-SWE-agent ProgramBench baseline documentation and prompt
  trust: 0.9
related:
- benchmark/swe-sweep
- benchmark/swe-bench
- benchmark/terminal-bench
---

## What It Tests

Whether a software engineering agent can **design and rebuild a complete program from scratch** using only an opaque binary and usage docs.

- **Scale** — 200 open-source projects, from command-line interface (CLI) utilities to FFmpeg, SQLite, and the PHP interpreter (median 8,635 source lines).
- **No source or skeleton** — source files are stripped, and the agent chooses its own programming language, architecture, and build setup.
- **Specification discovery** — the agent must query `./executable` via normal inputs to infer undocumented edge cases and behavior.
- **Strict isolation** — internet access is blocked, and the reference binary has execute-only permissions to block disassembly or tracing.

## How It Scores

Hidden **behavioral `pytest` suites** (248,853 test functions across all 200 tasks; median 770 per task) compare the rebuilt binary's outputs against the reference executable.

- **Resolved** — percentage of tasks passing every hidden behavioral test with no cheating flags.
- **Almost** — leaderboard metric for tasks passing at least 95% of all behavioral tests.
- **Partial credit** — the paper also tracks `% Tests Passed` per task, though a single failed test can signal a fundamental flaw.

## Format

An agent runs inside a `linux/amd64` Docker container (`ubuntu:22.04`) with no internet and submits a `.tar.gz` codebase containing a `./compile.sh` build script.

- **Baseline scaffold** — paper runs and public board entries use `mini-SWE-agent` with up to 1,000 steps and 6 hours per task.
- **Test origin** — suites combine harvested repository tests with coverage-guided agent tests filtered by an assertion-quality linter.
- **Licence** — MIT License across both `facebookresearch/ProgramBench` and `programbench/ProgramBench-Tests`.

## Limitations

- **Lower-bound testing.** Finite behavioral suites under-approximate full program behavior, so passing solutions can still fail on untested inputs.
- **No resource checks.** Tests verify input-output equivalence only and ignore runtime speed, memory use, or binary size.
- **Architecture and scaffold lock-in.** Task containers are `linux/amd64` only, and board scores all use `mini-SWE-agent`.

## Example

From the `mini-swe-agent` ProgramBench baseline prompt (`instance_template`, used for tasks such as `abishekvashok__cmatrix.5c082c6` in `facebookresearch/ProgramBench`):

> "Build a new implementation from scratch that matches the behavior of the reference executable. The executable is located at `./executable` in the workspace root."

- **Allowed** — reading bundled documentation and running `./executable` with CLI flags, arguments, and terminal input.
- **Disallowed** — searching the web, decompiling `./executable` with tools like Ghidra or `objdump`, tracing it with `strace`, or wrapping the reference binary.
- **Deliverable** — an independent source tree and executable `./compile.sh` that compiles `./executable` on a clean checkout.
