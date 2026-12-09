---
id: benchmark/osworld
type: benchmark
slug: osworld
schema_version: 4.0
title: OSWorld
name: OSWorld (OSWorld-Verified and OSWorld 2.0)
category: Agent & Tool Use
description: 'A real-computer benchmark for computer-use agents: open-ended tasks across web and desktop apps, checked by execution-based scripts, with a long-horizon 2.0 successor.'
what_is_it: OSWorld is a real computer environment for multimodal agents, with task setup, execution-based evaluation and interactive learning. It was introduced in April 2024 by Tianbao Xie and colleagues at the University of Hong Kong, Salesforce Research, Carnegie Mellon University and the University of Waterloo. The original benchmark has 369 Ubuntu tasks involving real web and desktop apps, file input and output, and workflows spanning several applications, plus 43 supplementary Windows tasks. On 28 July 2025 it was upgraded to OSWorld-Verified, with fixed community-reported examples and cloud support that brings an evaluation within about an hour. OSWorld 2.0 (June 2026) is a separate set of 108 long-horizon workflows.
why_people_use_it: It tests whether an agent can operate a computer the way a person does, from screenshots and actions instead of a purpose-built API. Each task has a custom script that inspects the end state, so results are reproducible. The original paper reports that humans complete 72.36% of tasks. OSWorld 2.0 was built because the original tasks are short and narrow; its authors say a median task takes a person about 1.6 hours.
examples:
- 'From the OSWorld paper''s Table 1 (Chrome): ''Can you help me clean up my computer by getting rid of all the cookies that Amazon might have saved?'' An evaluation script then checks the resulting browser state.'
method: The agent sees the computer's screen, acts through the environment, and a task-specific script checks the final state; the original paper's experiments cap a run at 15 steps. In OSWorld 2.0 the primary result is binary completion within a 500-step budget, with a partial score from task-specific checkpoints (27.25 per task on average); 2.0 also adds a simulated user with bounded task knowledge and separate safety reports.
metric: 'Task success rate: tasks whose evaluation script passes / all tasks, in percent. OSWorld 2.0 reports binary task completion as the primary metric and a checkpoint-based partial score as a second number.'
format: Agentic, multi-step GUI control of a real or virtual computer. OSWorld 2.0 tasks span 31 self-hosted websites and desktop apps in seven professional domains; the 2.0 paper reports about 318 tool calls per task for one tested model, versus about 30 in OSWorld 1.0.
limitations: 'Scores depend on the version: OSWorld, OSWorld-Verified and OSWorld 2.0 are different task sets, and the maker points users to the Verified results. OSWorld 1.0 tasks are short and narrow, which is why the 2.0 authors built a longer set. Eight Google Drive tasks may fail to set up for network reasons, so some evaluations run 361 tasks instead of 369, and the 43 Windows tasks need activation because of copyright restrictions. Vendor tables label some results a subset, so check which tasks were run.'
citation: https://os-world.github.io
openness: open
openness_note: All 369 task configurations and evaluation scripts are public in the xlang-ai/OSWorld repository (evaluation_examples), and the OSWorld 2.0 authors release its 108 tasks, environment and self-hosted websites; the Windows tasks need an activated Windows image.
worked_examples:
- task_type: Multi-app desktop workflow (OSWorld 1.0 / Verified)
  input: 'Desktop shows LibreOffice Calc and a local folder `/home/user/reports/` containing three monthly CSVs. Instruction: ''Combine the three CSVs into one workbook, add a Total column summing Jan-Mar per row, and save it as `/home/user/reports/q1_summary.xlsx`.'''
  success:
    answer: Inspect the CSV headers via terminal or Calc, merge rows cleanly into one sheet, enter the `=SUM(B2:D2)` formula down the Total column, save to `/home/user/reports/q1_summary.xlsx`, and verify the file on disk before terminating.
    why: The target `.xlsx` exists at the exact path with matching cell values and formulas, so the task-specific Python evaluator passes.
  failure:
    answer: Save the merged workbook to `/home/user/Desktop/q1_summary.xlsx` (or save as `.csv`, stripping formulas) and declare completion.
    why: The evaluation script checks `/home/user/reports/q1_summary.xlsx` and inspects cell values/formulas; wrong path or wrong file format fails the final-state check (0 score).
  checks: Following exact filesystem paths, formats, and formula requirements across real desktop apps rather than stopping once a plausible file exists.
  scoring: 'Task success rate: tasks whose evaluation script passes / all tasks, in percent. OSWorld 2.0 reports binary task completion as the primary metric and a checkpoint-based partial score as a second number.'
- task_type: Browser and system settings (OSWorld 1.0 / Verified)
  input: 'Ubuntu desktop with Chrome open. Instruction: ''Set Chrome to block third-party cookies in settings and clear any existing browsing history from the last 24 hours.'''
  success:
    answer: Open `chrome://settings/cookies`, select third-party cookie blocking, then open Clear browsing data, set time range to Last 24 hours with Browsing history checked, confirm, and wait for the UI update to flush to Chrome's profile preferences.
    why: Chrome's on-disk `Preferences` JSON and History SQLite database reflect both changes, so the final-state script passes.
  failure:
    answer: Toggle third-party cookie blocking in the UI, open Clear browsing data, click Clear data with the default 'Last hour' range still selected, and finish.
    why: Leaving the default 'Last hour' time range leaves older entries from the last 24 hours intact in the History database, so the evaluator fails the history check.
  checks: Verifying every sub-constraint in a multi-step GUI dialog instead of accepting default dialog options.
  scoring: 'Task success rate: tasks whose evaluation script passes / all tasks, in percent. OSWorld 2.0 reports binary task completion as the primary metric and a checkpoint-based partial score as a second number.'
- task_type: Long-horizon workflow with implicit state (OSWorld 2.0)
  input: 'An expense-reimbursement task: follow a policy PDF and submit a travel claim on a self-hosted web portal, where the policy requires an internal project code stored only with the simulated user.'
  success:
    answer: Read the policy PDF, notice the required project code is missing from local files, ask the simulated user for the code, enter it alongside receipts and totals, verify the confirmation state on the portal, and submit.
    why: Asking the simulated user recovers the hidden state and satisfies all portal checkpoints, earning binary completion and full checkpoint credit.
  failure:
    answer: Read the policy PDF, invent a plausible project code matching the example format in the PDF, submit the form, and report done without verifying the portal rejection banner.
    why: Guessing hidden state instead of querying the simulated user causes the reimbursement portal's backend validation check to fail, losing binary completion (even if early steps earned partial checkpoints).
  checks: Eliciting unobserved constraints from the simulated user and verifying post-submission state over a long workflow.
  scoring: 'Task success rate: tasks whose evaluation script passes / all tasks, in percent. OSWorld 2.0 reports binary task completion as the primary metric and a checkpoint-based partial score as a second number.'
tags:
- agent
- computer-use
- gui
- desktop
- versioned
updated: '2026-12-09'
sources:
- url: https://arxiv.org/abs/2404.07972
  title: 'OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments (arXiv:2404.07972)'
  trust: 0.95
- url: https://arxiv.org/html/2404.07972
  title: OSWorld paper, full text (arXiv HTML)
  trust: 0.95
- url: http://osworld-v1.xlang.ai/
  title: OSWorld — project site (OSWorld-Verified results, data links)
  trust: 0.95
- url: https://arxiv.org/abs/2606.29537
  title: 'OSWorld 2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks (arXiv:2606.29537)'
  trust: 0.95
- url: https://arxiv.org/html/2606.29537
  title: OSWorld 2.0, full text (arXiv HTML)
  trust: 0.95
- url: https://github.com/xlang-ai/OSWorld
  title: xlang-ai/OSWorld — official repository (tasks in evaluation_examples)
  trust: 0.9
- url: https://osworld-v2.xlang.ai/
  title: OSWorld 2.0 — project site and task showcase
  trust: 0.9
- url: https://github.com/xlang-ai/OSWorld-V2
  title: xlang-ai/OSWorld-V2 — official OSWorld 2.0/2.1 repository (Apache-2.0)
  trust: 0.9
- url: https://huggingface.co/datasets/xlangai/osworld_v2_tasks
  title: xlangai/osworld_v2_tasks — gated OSWorld 2.0/2.1 task classes on Hugging Face
  trust: 0.9
related:
- benchmark/agents-last-exam
- benchmark/terminal-bench
---

## What It Tests

Whether an agent can **operate a real computer** to finish open-ended tasks.

| Set | Released | Tasks | Notes |
|---|---|---|---|
| OSWorld | Apr 2024 | 369 Ubuntu + 43 Windows | Web and desktop apps, files, multi-app workflows |
| OSWorld-Verified | Jul 2025 | 369 | Fixed community-reported examples, cloud evaluation |
| OSWorld 2.0 | Jun 2026 | 108 | Long-horizon workflows, median about 1.6 human hours |

2.0 targets what the original under-represents: streaming interaction, dynamic environments, cross-source reasoning, implicit-state inference and visual-spatial precision.

## How It Scores

A **task-specific execution script** inspects the final state of the computer.

- **Original** — each task has an initial-state configuration and a custom evaluation script; success rate = passed tasks / all tasks.
- **Human baseline** — 72.36% in the original paper.
- **2.0** — binary completion at a 500-step budget is primary; a partial score from task-specific checkpoints (27.25 per task on average) is secondary.
- **Safety** — 2.0 adds separate safety reports on safety-sensitive actions.

## Format

Screenshot-driven agent loops over many steps.

- **Original** — real apps such as Chrome and Thunderbird on Ubuntu; tasks in `xlang-ai/OSWorld` under `evaluation_examples`.
- **2.0** — authentic input files, stateful user profiles, 31 self-hosted websites so runs are reproducible, and a **simulated user** that answers clarifying questions only from its configured knowledge.

## Limitations

- **Three task sets.** Cite the version; Verified fixed examples in the original set.
- **Short tasks in 1.0.** That is the reason for the longer 2.0 set.
- **Subsets.** Eight Google Drive tasks can be dropped (361 tasks); the 43 Windows tasks need activation.
- **Vendor subsets.** Check which tasks a reported number used.

## Example

From the OSWorld paper's Table 1, a **Chrome** task:

> "Can you help me clean up my computer by getting rid of all the cookies that Amazon might have saved?"

- **Setup** — an initial-state configuration prepares the browser before the agent starts.
- **Agent** — works from screenshots, clicking and typing through the browser.
- **Grading** — the paper lists this task among its examples of annotated evaluation scripts: a script checks the resulting browser state, and the task passes only if that check holds.

## How To Run It

OSWorld runs on the makers' **`desktop_env` harness** (`xlang-ai/OSWorld` for 1.0/Verified and `xlang-ai/OSWorld-V2` for 2.0/2.1).

- **Run guide** — [OSWorld README](https://github.com/xlang-ai/OSWorld#readme): VMware/VirtualBox, KVM Docker, cloud setup, and `python run.py`; see the [OSWorld-V2 README](https://github.com/xlang-ai/OSWorld-V2#readme) for 2.1 setup.
- **Framework docs** — [OSWorld setup guideline](https://github.com/xlang-ai/OSWorld/blob/main/SETUP_GUIDELINE.md) and [OSWorld 2.1 evaluation guide](https://github.com/xlang-ai/OSWorld-V2/blob/main/docs/PUBLIC_EVALUATION_GUIDELINE_v2.1.md): Google account, proxy, and asset configuration.
- **Task data** — [evaluation_examples on GitHub](https://github.com/xlang-ai/OSWorld/tree/main/evaluation_examples) for 1.0/Verified, and [xlangai/osworld_v2_tasks on Hugging Face](https://huggingface.co/datasets/xlangai/osworld_v2_tasks) for gated 2.0/2.1 task classes.
- **Leaderboard** — [OSWorld project site](http://osworld-v1.xlang.ai/) for Verified results and [OSWorld 2.0 site](https://osworld-v2.xlang.ai/) for 2.0 results.
- **Versions** — [OSWorld-V2 releases](https://github.com/xlang-ai/OSWorld-V2/blob/main/benchmark_releases/README.md): version matrix (`osworld-v2.1` recommended).
- **Paper** — [arXiv:2404.07972](https://arxiv.org/abs/2404.07972) (OSWorld) and [arXiv:2606.29537](https://arxiv.org/abs/2606.29537) (OSWorld 2.0).
