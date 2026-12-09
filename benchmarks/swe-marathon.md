---
id: benchmark/swe-marathon
type: benchmark
slug: swe-marathon
schema_version: 4.0
title: SWE-Marathon
name: SWE-Marathon
category: Code Generation
description: A benchmark of 20 project-scale software-engineering tasks, such as library rewrites and product clones, that need agent runs of 2 to 10 hours.
what_is_it: 'SWE-Marathon (Desai et al., arXiv, June 2026; 26 authors) is a benchmark of 20 long-horizon tasks curated from real open-source and research codebases. It targets work that resists single-test verification, in four families: library clones and reproductions (8 tasks), product clones (5), ML engineering (5) and algorithmic optimization (2). Each task has a unique executable environment, a human-written reference solution and multi-layer verification. The paper evaluates 1,300 trajectories: 13 agent-model configurations x 20 tasks x 5 trials.'
why_people_use_it: Current agent benchmarks mostly cover short tasks such as single pull requests or small tickets. SWE-Marathon measures planning, long-context understanding and memory use over multi-hour rollouts in large codebases; logged attempts average 27.2 million tokens. The authors name poor self-verification, self-reported infeasibility and premature termination as common failure modes.
method: 'Agents run for a per-task wall-clock limit of 2 to 10 hours inside the task''s executable environment, with visible development feedback. Final scoring uses hidden verifiers of six kinds: dense test suites, behavioural parity with a reference implementation, performance gates, deterministic replay, integrity checks and computer-use agentic verifiers; some product clones add a browser-based UX stage. Trajectories are audited afterwards for reward hacking.'
metric: pass@1 (resolved rate) = trials whose submission passes the task verifier / trials run.
format: Agentic, ultra-long-horizon; one executable environment per task with a reference solution and hidden multi-layer verification.
limitations: 'The set is small: 20 tasks, so a few tasks swing results. Long runs are expensive, which limits repeats. Some tasks need verifiers that go beyond unit tests, such as computer-use checks for product clones, and the authors report reward-hacking behaviour in 13.8% of rollouts.'
citation: https://arxiv.org/abs/2606.07682
openness: open
openness_note: The authors state that the benchmark, its evaluation code and agent trajectories are released at swe-marathon.org; hidden verifiers are withheld from agents during runs, and no licence for the tasks is stated.
worked_examples:
- task_type: Library rewrite (library clones and reproductions)
  input: Port a large Java graph-visualization tool to Rust so that it behaves the same on inputs the agent has never seen. The agent works up to several hours in its own environment and sees only visible development feedback.
  success:
    answer: Rebuilds the tool module by module, writes its own comparison tests against the Java original, and keeps working until parity checks agree across varied inputs.
    why: The hidden verifier compares behaviour with the reference implementation on inputs the agent did not see, and the port matches.
  failure:
    answer: Ports the main code path, sees the visible examples pass, and stops, reporting the rest as too hard.
    why: The hidden parity and integrity checks cover features the agent skipped, so the trial fails; the paper names premature termination and self-reported infeasibility as common failure modes.
  checks: Whether the agent can plan, sustain and self-verify a multi-hour port.
  scoring: 'pass@1: a trial passes only if its submission passes the task verifier; the score is passed trials / trials run.'
- task_type: Product clone (graded through its user interface)
  input: 'Build a spreadsheet application that behaves like a familiar one: cells, formulas and recalculation. A deterministic stage checks the core and a computer-use agent then operates the finished product.'
  success:
    answer: Implements formulas with dependency tracking, so editing one cell updates every cell that depends on it, then clicks through the app itself to check.
    why: Both the deterministic stage and the agentic user-experience stage pass.
  failure:
    answer: Formulas calculate correctly on first entry, but editing a cell leaves dependent cells stale, and the agent never tests an edit.
    why: The agentic stage finds the stale cells; for such tasks the trial reward is the minimum of the deterministic and agentic stages, so one weak stage fails the trial.
  checks: Whether the agent checks its own product the way a user would, not just its unit tests.
  scoring: pass@1 over hidden verifiers; for some product clones the trial reward is the minimum of the deterministic and agentic stages.
- task_type: ML engineering under a performance gate
  input: Implement a GPU kernel for a named operation from a protein-structure model in Triton. It must give correct outputs and run under a stated latency limit.
  success:
    answer: Writes a kernel, checks its outputs against a reference, profiles it and tunes tile sizes until it is under the limit.
    why: The correctness test and the performance gate both pass in the hidden verifier.
  failure:
    answer: Delivers a correct but untuned kernel that is slower than the limit and declares it done.
    why: The performance gate fails even though the outputs are right, so the trial scores zero.
  checks: Whether the agent keeps optimizing until a measured target is met.
  scoring: 'pass@1: the trial passes only if every verifier layer, including the performance gate, passes.'
tags:
- coding
- agent
- ultra-long-horizon
- project-scale
updated: '2026-12-09'
sources:
- url: https://arxiv.org/abs/2606.07682
  title: 'SWE-Marathon: Can Agents Autonomously Complete Ultra-Long-Horizon Software Work? (Desai et al., 2026)'
  trust: 0.95
- url: https://arxiv.org/html/2606.07682
  title: SWE-Marathon, full text (arXiv HTML)
  trust: 0.95
- url: https://swe-marathon.org/
  title: SWE-Marathon project site (named in the paper's abstract)
  trust: 0.9
related:
- benchmark/frontierswe
- benchmark/deepswe
---

## What It Tests

Whether an agent can sustain **project-scale software work** over hours.

- **Library clones and reproductions (8)** — rebuild or port an existing library or tool.
- **Product clones (5)** — recreate an application, some graded through its user interface.
- **ML engineering (5)** — machine-learning systems work, such as fast GPU kernels.
- **Algorithmic optimization (2)** — hit a performance target on a defined problem.

## How It Scores

**pass@1** = trials that pass the task's hidden verifier / trials run.

- **Hidden verifiers** — test suites, parity with a reference, performance gates, deterministic replay, integrity checks and computer-use agents.
- **UX stage** — for some product clones the trial reward is the minimum of the deterministic and agentic stages.
- **Audit** — trajectories are reviewed afterwards for reward hacking.

## Format

20 tasks, each with its own executable environment and a wall-clock limit of **2 to 10 hours**. The paper ran 13 agent-model configurations, 5 trials each: 1,300 trajectories.

## Limitations

- **Small set.** 20 tasks.
- **Cost.** Multi-hour runs limit repeats.
- **Gaming risk.** Reward hacking appeared in 13.8% of rollouts.

## Example

From the paper's task list:

- **biofabric-rust-rewrite** — port a 70,000-line Java graph-visualization tool to Rust.
- **excel-clone** — build an Excel-like spreadsheet, with the user experience checked by an agentic verifier.
- **trimul-cuda** — implement AlphaFold-3's TriMul operation in Triton under a latency gate.

Each is scored by its hidden verifier; the agent sees only the visible development feedback while it works.

## How To Run It

The authors say the benchmark, evaluation code and agent trajectories are released at the project site; no run guide could be read.

- **Task data** — [swe-marathon.org](https://swe-marathon.org/): the site named in the paper's abstract; its page text did not render when fetched, so its contents are unconfirmed.
- **Paper** — [arXiv 2606.07682](https://arxiv.org/abs/2606.07682).
