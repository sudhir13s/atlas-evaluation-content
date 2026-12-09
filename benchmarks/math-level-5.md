---
id: benchmark/math-level-5
type: benchmark
slug: math-level-5
schema_version: 4.0
title: MATH Level 5
name: MATH Level 5
category: Math & Logic
description: The 1,324 hardest (level 5) problems of the MATH test set, run and graded by Epoch AI; a subset of MATH, not the full benchmark.
what_is_it: MATH Level 5 is the hardest tier of the MATH dataset (Hendrycks et al., 2021), whose problems come from competitions such as the AMC 10, AMC 12 and AIME. MATH has 12,500 problems (7,500 training, 5,000 test); this subset is the 1,324 level-5 problems of the test set. Epoch AI runs it and publishes the results at epoch.ai/benchmarks.
why_people_use_it: Epoch AI says it uses the level-5 subset because current models have not saturated it, which gives informative results without running all 5,000 test questions. Every model is run by Epoch with the same prompt and the same scorers, so results are an independent re-run rather than vendor-reported figures.
method: 'Each problem is sent with a prompt asking for a step-by-step solution whose last line is "ANSWER: $ANSWER"; a response without that line scores zero. Epoch AI runs three scorers: normalized string match, symbolic equivalence (SymPy), and a model-graded equivalence check in which gemini-1.5-flash-002 judges whether the answer matches the target. Epoch''s charts use the model-graded scorer unless noted otherwise.'
metric: Accuracy = problems judged correct / 1,324, in percent (higher is better).
format: '0-shot, step-by-step solution ending in a line "ANSWER: $ANSWER" (no \boxed answer needed).'
limitations: 'It covers only level-5 problems, so its numbers are not comparable with full-MATH or MATH-500 numbers. The result depends on the scorer: Epoch reports a string-match, a symbolic and a model-graded score, and a response that omits the "ANSWER:" line gets no credit even when the working is right.'
citation: https://epoch.ai/benchmarks/math-level-5
openness: open
openness_note: The problems are the public MATH test set and Epoch AI publishes its task code (prompt, level filter and scorers) as a public Inspect gist, so anyone can rerun it; only Epoch's own runs are official.
worked_examples:
- task_type: Level-5 algebra (symmetric polynomials & formatting contract)
  input: 'Solve step by step and end with `ANSWER: $ANSWER`: Let r, s, t be the roots of x^3 - 6x^2 + 11x - 6 = 0. Compute r^3 + s^3 + t^3.'
  success:
    answer: 'Using Newton''s sums with p1 = 6, p2 = 36 - 22 = 14, and p3 = 6*14 - 11*6 + 18 = 36.

      ANSWER: 36'
    why: Computes the exact symmetric sum and places `36` on the required final `ANSWER:` line, passing string, symbolic, and model-graded checks.
  failure:
    answer: 'Since the roots are 1, 2, 3, their cubes are 1 + 8 + 27 = 36. Therefore \boxed{36}.'
    why: 'The mathematical answer 36 is right, but omitting the required `ANSWER: $ANSWER` final line causes Epoch AI''s parser to score the response 0.'
  checks: Both level-5 algebraic calculation and strict adherence to Epoch's `ANSWER:` line contract.
  scoring: 'Accuracy = problems judged correct / 1,324, in percent (requires final line ''ANSWER: $ANSWER'').'
- task_type: Level-5 number theory (modular inverse & order)
  input: 'Solve step by step and end with `ANSWER: $ANSWER`: Find the remainder when 3^2025 is divided by 17.'
  success:
    answer: 'By Fermat''s little theorem, 3^16 ≡ 1 (mod 17). Since 2025 = 16*126 + 9, we need 3^9 mod 17. 3^4 = 81 ≡ 13 ≡ -4, so 3^8 ≡ 16 ≡ -1, and 3^9 ≡ -3 ≡ 14 (mod 17).

      ANSWER: 14'
    why: Correctly reduces the exponent mod 16 and evaluates 3^9 mod 17 with the required final line.
  failure:
    answer: 'Using Euler''s totient phi(17) = 16, 2025 mod 16 = 9; 3^4 = 81 ≡ 13, 13^2 = 169 ≡ 16, and 16*3 = 48 ≡ 15 (mod 17).

      ANSWER: 15'
    why: Arithmetic slip in the final modular reduction (48 mod 17 is 14, not 15); all three Epoch scorers reject 15.
  checks: Multi-step modular arithmetic without sign or remainder slips at the final reduction.
  scoring: 'Accuracy = problems judged correct / 1,324, in percent (requires final line ''ANSWER: $ANSWER'').'
- task_type: Level-5 counting & probability (equivalent fraction forms)
  input: 'Solve step by step and end with `ANSWER: $ANSWER`: A fair coin is tossed 6 times. What is the probability that no two heads occur consecutively? Express your answer as a reduced fraction.'
  success:
    answer: 'Valid binary strings of length 6 without ''HH'' follow Fibonacci: F(8) = 21 out of 2^6 = 64 outcomes.

      ANSWER: 21/64'
    why: Counts valid strings accurately and reports 21/64 on the `ANSWER:` line (even `\frac{21}{64}` passes Epoch's symbolic and model-graded checks).
  failure:
    answer: 'There are 6 + 1 = 7 placements for 0 or 1 heads, C(5,2) = 10 for 2 heads, and C(4,3) = 4 for 3 heads, wait: C(6,0)+C(5,1)+C(4,2)+C(3,3) gives 1+5+6+1 = 13 out of 64.

      ANSWER: 13/64'
    why: Applies the stars-and-bars gap formula with off-by-one slot counts (using n-k+1 wrong, missing 3-head placements); 13/64 fails against 21/64.
  checks: Avoiding off-by-one errors in constrained combinatorial counting.
  scoring: 'Accuracy = problems judged correct / 1,324, in percent (requires final line ''ANSWER: $ANSWER'').'
tags:
- math
- competition
- subset
- epoch-ai
- independent-run
updated: '2026-12-09'
sources:
- url: https://epoch.ai/benchmarks/math-level-5
  title: MATH Level 5 (Epoch AI benchmarks)
  trust: 0.95
- url: https://gist.github.com/tadamcz/e639d7df0663a9c2e15ac7f97275b01b
  title: MATH Level 5 task definition used by Epoch AI (Inspect)
  trust: 0.9
- url: https://arxiv.org/abs/2103.03874
  title: Measuring Mathematical Problem Solving With the MATH Dataset (arXiv:2103.03874)
  trust: 0.95
- url: https://epoch.ai/benchmarks
  title: Epoch AI, Capabilities & benchmarking
  trust: 0.9
related:
- benchmark/math
- benchmark/otis-mock-aime-2024-2025
---

## What It Tests

Whether a model can solve the **hardest competition problems in MATH**.

- **Level 5 only** — the top difficulty tier of the MATH test set, 1,324 problems.
- **Competition sources** — AMC 10, AMC 12, AIME and similar contests.
- **Parent benchmark** — MATH, which has its own record.

## How It Scores

**Accuracy** on the final answer.

- **Answer line** — only the last line, "ANSWER: $ANSWER", is read.
- **Three scorers** — string match, symbolic equivalence, and a model judge (gemini-1.5-flash-002).
- **Headline** — Epoch's charts use the model-judged score unless they say otherwise.

## Format

Zero-shot. The prompt asks for a step-by-step solution and an answer on its own final line; a `\boxed{}` answer is not needed.

- **Task code** — a public Inspect gist from Epoch AI keeps only records whose level is 5.
- **Data copy** — the gist loads a stand-in copy of the MATH test split, and its code comment says this is because of DMCA (copyright takedown) issues with the official dataset copy.

## Limitations

- **Subset.** Numbers are not comparable with full-MATH or MATH-500 numbers.
- **Scorer-dependent.** String, symbolic and model-graded scores can differ.
- **Strict format.** A missing "ANSWER:" line scores zero.

## Example

Epoch AI's page shows no individual problem, so this describes the format. A model receives one level-5 problem with the instruction to solve it step by step and end with the line "ANSWER: $ANSWER". It works through the solution and puts its final answer alone on the last line. The scorer compares that answer with the key; "5/2" and "2.5" count as the same under the symbolic check.

## How To Run It

Epoch AI runs MATH Level 5 independently on **Inspect** and publishes its exact task definition so anyone can reproduce the setup locally.

- **Run guide** — [Epoch AI Inspect task gist](https://gist.github.com/tadamcz/e639d7df0663a9c2e15ac7f97275b01b): Inspect task filtering the MATH test split to level 5 with Epoch's prompt and three scorers (string match, SymPy, and LLM judge).
- **Leaderboard** — [Epoch AI MATH Level 5](https://epoch.ai/benchmarks/math-level-5): official benchmark chart (Epoch AI's own runs only).
- **Paper** — [arXiv:2103.03874](https://arxiv.org/abs/2103.03874) (parent MATH dataset).
