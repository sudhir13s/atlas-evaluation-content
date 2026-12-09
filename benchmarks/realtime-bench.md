---
id: benchmark/realtime-bench
type: benchmark
slug: realtime-bench
schema_version: 4.0
title: Realtime-Bench
name: Realtime-Bench
category: Agent & Tool Use
description: A benchmark of 50 dynamic web and game tasks where environments keep evolving while an agent thinks, testing accuracy under real-time latency constraints.
what_is_it: Realtime-Bench, introduced in October 2026 (arXiv:2610.22155) by researchers from UT Austin, Ohio State, UIUC, NVIDIA, Northwestern, and Steadyworks, evaluates whether multimodal and streaming agents can act effectively while a world changes in real time. It comprises 50 dynamic tasks (30 web workflows and 20 adapted open-source games), split into 20 public tasks and 30 private held-out tasks. Timers, opponents, and live records advance while the model deliberates, so slow responses miss deadlines or lose games.
why_people_use_it: Prior evaluations of real-time models focus on speech quality or passive perception, leaving time-sensitive action in evolving environments untested. Realtime-Bench compares three clock protocols—Wall, Token, and Paused—to separate serving latency from a model's temporal awareness and reasoning-versus-speed trade-offs. In the paper's 12-model evaluation under Wall Clock, top single-run success reached 44.0% and top Pass^3 reached 36%, while a 27-person human study scored 72.0% on games versus 31.7% for the best model.
method: Built on Harbor (`rtbench`) for Linux with `uv` and Apptainer, the harness streams Set-of-Marks (SoM) annotated screenshots at 1 frame per second (FPS) by default for up to 5 minutes per episode. At each observation, the model emits a GUI action (`click`, `type`, `scroll`, or `wait`), and the environment advances by `Δt` before applying it—actual inference latency under Wall Clock, output tokens divided by 64 tokens per frame under Token Clock, or zero delay under Paused Clock. Official leaderboard entries run 3 trials on the 20 public tasks in turn-based mode, after which maintainers evaluate the 30 private tasks.
metric: 'Pass rate (fraction of tasks solved before completion or the 5-minute horizon, where fail, timeout, and error score 0). Official 3-trial evaluations report pass^k (succeeding on all k attempts, k in {1, 2, 3}) and pass@k (succeeding on at least one of k attempts).'
format: Multi-step multimodal GUI control at 1 FPS over a 5-minute episode using SoM-annotated screenshots (or observation JSON for decision models); turn-based mode is required for the leaderboard, while live streaming sessions are reported separately.
limitations: 'Thirty of the 50 tasks are private and run only by the maintainers, and local runs require Linux and Apptainer with fakeroot. The default 1 FPS observation rate misses brief events between frames even with zero inference delay. Results across Wall, Token, and Paused clocks, different frame rates, or different durations are not comparable, and native streaming APIs are excluded from the main leaderboard. Provider or harness errors (26 of 3,090 rollouts in the paper) count as failures in official runs.'
citation: https://arxiv.org/abs/2610.22155
openness: partly-open
openness_note: The MIT-licensed evaluation harness and 20 public tasks (12 web, 8 game) are public in RealtimeAgents/Realtime-Bench on GitHub, while 30 scored tasks (18 web, 12 game) stay private with the maintainers.
tags:
- agent
- real-time
- multimodal
- gui
- latency
- games
updated: '2026-12-09'
sources:
- url: https://arxiv.org/abs/2610.22155
  title: 'Realtime-Bench: Can Frontier Models Solve Real-time Interactive Problems? (arXiv:2610.22155)'
  trust: 0.95
- url: https://arxiv.org/html/2610.22155v5
  title: Realtime-Bench paper, full text (arXiv HTML)
  trust: 0.95
- url: https://realtimeagents.org/
  title: Realtime-Bench — project site, task previews, and leaderboard
  trust: 0.95
- url: https://github.com/RealtimeAgents/Realtime-Bench
  title: RealtimeAgents/Realtime-Bench — official harness and public tasks
  trust: 0.9
- url: https://github.com/RealtimeAgents/Realtime-Bench/blob/main/realtime_tasks/game/gomoku/instruction.md
  title: Realtime-Bench public task gomoku, instruction.md
  trust: 0.9
related:
- benchmark/osworld
- benchmark/terminal-bench
---

## What It Tests

Whether a multimodal or streaming agent can **perceive an evolving environment and act on time** when delays invalidate actions.

- **Scale** — 50 dynamic tasks total (30 web workflows, 20 open-source games): 20 public (`12` web, `8` game) and 30 private (`18` web, `12` game).
- **Three capabilities** — tracking temporal state, balancing deliberation depth against remaining time, and choosing actions that stay valid when executed.
- **Three clock protocols** — Wall Clock (real latency), Token Clock (standardized token-to-time cost), and Paused Clock (zero inference delay baseline).
- **Human comparison** — humans beat the top agent on fast games (72.0% vs 31.7%) while frontier models lead on rule-heavy web tasks (52.2% vs 7.3%).

## How It Scores

Each episode runs up to **five simulated minutes** and ends on task success, failure, timeout, or infrastructure error (`1` for pass, `0` otherwise).

- **Pass rate** — share of tasks solved per run, with Wall Clock in turn-based mode as the official leaderboard setting.
- **Consistency (`pass^k` and `pass@k`)** — official submissions run three trials per task (`k` in `{1, 2, 3}`), measuring all-pass reliability and any-pass coverage.
- **No cross-protocol mixing** — scores from Token Clock, Paused Clock, streaming sessions, or non-1 FPS runs are not comparable to Wall Clock leaderboard scores.

## Format

An agent observes **Set-of-Marks (SoM)** screenshots at **1 frame per second (FPS)** via Harbor (`rtbench`) and responds with GUI actions such as `click`, `type`, `scroll`, or `wait`.

- **Token Clock rate** — default `64` output tokens per simulated frame/second, isolating verbosity from provider serving speed.
- **Streaming mode** — OpenAI Realtime and Gemini Live streaming sessions are supported and reported separately from the turn-based leaderboard.
- **Licence** — MIT License on `RealtimeAgents/Realtime-Bench`.

## Limitations

- **Partial task visibility.** Only 20 tasks are public; the 30 private tasks require maintainer evaluation, and local execution requires Linux plus Apptainer with fakeroot.
- **Frame-rate ceiling.** At 1 FPS, fast game events can occur between consecutive frames even under Paused Clock.
- **Transient faults.** Provider or sandbox errors count as failed trials in official 3-run submissions.

## Example

From the public game task **gomoku** (`realtime_tasks/game/gomoku/instruction.md` in `RealtimeAgents/Realtime-Bench`):

> "Win Gomoku as Black against the Easy computer playing White: be first to place five Black stones in a row horizontally, vertically or diagonally on the 15x15 board. You lose if White gets five in a row first or if the Move clock in the top bar reaches 0 on your turn."

- **Environment** — a live 15x15 Gomoku match where the Move clock counts down to zero on the agent's turn.
- **Temporal pressure** — even a strong move loses the game if model deliberation exceeds the turn clock.
- **Action interface** — the agent inspects the 1 FPS SoM board screenshot and clicks an open intersection before timeout.
