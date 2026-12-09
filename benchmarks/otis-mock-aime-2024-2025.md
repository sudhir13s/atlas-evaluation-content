---
id: benchmark/otis-mock-aime-2024-2025
type: benchmark
slug: otis-mock-aime-2024-2025
schema_version: 4.0
title: OTIS Mock AIME 2024-2025
name: OTIS Mock AIME 2024-2025
category: Math & Logic
description: 45 competition-style math problems with integer answers from 0 to 999, taken from three OTIS Mock AIME exams and run by Epoch AI.
what_is_it: 'The OTIS Mock AIME is an unofficial annual exam meant to emulate the American Invitational Mathematics Examination (AIME): 15 problems in 3 hours, each with an integer answer from 000 to 999. Its problems are written by students of Olympiad Training for Individual Study (OTIS), a proof-based olympiad training programme, and Evan Chen runs the exam. Epoch AI''s benchmark uses the 45 problems of three editions (2024, 2025 I and 2025 II) and publishes results at epoch.ai/benchmarks.'
why_people_use_it: Epoch AI describes the problems as harder than MATH Level 5 but easier than FrontierMath, which places the benchmark between the two. The exam's author says the Mock AIME is somewhat harder than the real AIME, by perhaps 2 to 4 problems.
method: 'Each problem is sent with a prompt saying it is an AIME problem whose answer is an integer from 000 to 999, asking for step-by-step work ending in "ANSWER: X". Since September 2025 a model-based extractor pulls out the final answer without seeing the key, and that answer is checked for an exact match. Before then, a model scorer compared the response with the true answer. For the 3 problems that contain an image, the image is left out and the TikZ or Asymptote code that draws it is included instead.'
examples:
- 'OTIS Mock AIME 2024, Problem 1 (Evan Chen''s public solutions report): Compute the number of real numbers x such that 0 < x <= 100 and x^2 equals floor(x) times ceiling(x). (answer: 199)'
metric: Accuracy = problems whose extracted integer equals the answer key / 45, in percent (higher is better).
format: '0-shot, step-by-step solution ending in "ANSWER: X", where X is an integer from 000 to 999.'
limitations: Epoch AI notes that its earlier model scorer had idiosyncrasies, including a tendency to grade blank answers as correct, which led to the September 2025 change; scores from before and after the change were produced by different graders. Image problems are given as drawing code, not as images. The exams and their solutions are posted publicly, so problems can enter later training data.
citation: https://epoch.ai/benchmarks/otis-mock-aime-2024-2025
openness: open
openness_note: The three exams and their solutions with answer keys are posted as PDFs on Evan Chen's site, and Epoch AI's page states its prompt and scoring, so anyone can rerun the benchmark; no licence is stated for the problems.
worked_examples:
- task_type: Number theory — Euler totient / inclusion-exclusion
  input: 'How many positive integers n <= 420 are relatively prime to 30? End your step-by-step solution with `ANSWER: X`, where X is an integer from 000 to 999.'
  success:
    answer: 'Factor 30 = 2 * 3 * 5. Since 420 = 14 * 30 is a multiple of 30, count φ(30) = 30 * (1/2) * (2/3) * (4/5) = 8 coprime residues per block of 30, giving 14 * 8 = 112. ANSWER: 112'
    why: 'Uses the exact totient count over full periods of 30 and formats the final integer as `ANSWER: 112`, matching the key.'
  failure:
    answer: 'Subtract multiples of 2, 3, and 5 (210 + 140 + 84 = 434), add back pairwise overlaps (70 + 42 + 28 = 140), and forget to subtract the triple overlap (420/30 = 14), obtaining 420 - 434 + 140 = 126. ANSWER: 126'
    why: Dropping the three-set term in inclusion-exclusion leaves 126 instead of 112; the extracted integer fails the exact-match check against 112.
  checks: 'Applying multi-step inclusion-exclusion without sign or overlap omissions and emitting the required `ANSWER: X` format.'
  scoring: Accuracy = problems whose extracted integer equals the answer key / 45, in percent (higher is better).
- task_type: Combinatorics — lattice paths avoiding a point
  input: 'How many lattice paths from (0, 0) to (6, 5) using only unit steps right (+1, 0) and up (0, +1) avoid the point (3, 2)? End with `ANSWER: X`.'
  success:
    answer: 'Total paths are C(11, 5) = 462. Paths passing through (3, 2) equal C(5, 2) * C(6, 3) = 10 * 20 = 200, so avoiding paths are 462 - 200 = 262. ANSWER: 262'
    why: Multiplies the independent pre-(3,2) and post-(3,2) path counts before subtracting from the total, yielding the exact key 262.
  failure:
    answer: 'Total paths are C(11, 5) = 462, and miscount remaining steps from (3, 2) to (6, 5) as C(5, 3) = 10, giving 462 - 10 * 10 = 362. ANSWER: 362'
    why: Miscomputing the second segment length as 5 steps instead of (6-3)+(5-2) = 6 gives 362 instead of 262, scoring 0 on exact match.
  checks: Tracking coordinate differences accurately across complementary counting steps.
  scoring: Accuracy = problems whose extracted integer equals the answer key / 45, in percent (higher is better).
- task_type: Geometry — inradius and circumradius
  input: 'A right triangle has legs of length 21 and 28. Let r be its inradius and R be its circumradius. Compute r + 10R and end with `ANSWER: X`.'
  success:
    answer: 'The triangle is a 7-scaled 3-4-5 right triangle, so the hypotenuse is 35. Then r = (21 + 28 - 35)/2 = 7 and R = 35/2 = 17.5, so r + 10R = 7 + 175 = 182. ANSWER: 182'
    why: Applies the right-triangle inradius and circumradius identities accurately and finishes with the exact integer 182.
  failure:
    answer: 'Find hypotenuse 35 and r = 7, then round R = 35/2 down to 17 before multiplying by 10, yielding 7 + 170 = 177. ANSWER: 177'
    why: Integer-truncating R = 17.5 before scaling by 10 shifts the exact value to 177, which fails exact-match grading.
  checks: Preserving exact fractions until final combination rather than truncating intermediate quantities.
  scoring: Accuracy = problems whose extracted integer equals the answer key / 45, in percent (higher is better).
tags:
- math
- competition
- aime
- integer-answer
- epoch-ai
- independent-run
updated: '2026-12-09'
sources:
- url: https://epoch.ai/benchmarks/otis-mock-aime-2024-2025
  title: OTIS Mock AIME 2024-2025 (Epoch AI benchmarks)
  trust: 0.95
- url: https://gist.github.com/tadamcz/faf4681e154be2e4c8a6579d67aca7d3
  title: Mock AIME 2024-2025 task definition used by Epoch AI (Inspect)
  trust: 0.9
- url: https://web.evanchen.cc/mockaime.html
  title: OTIS Mock AIME (Evan Chen)
  trust: 0.95
- url: https://web.evanchen.cc/otis.html
  title: Olympiad Training for Individual Study (OTIS)
  trust: 0.9
- url: https://web.evanchen.cc/exams/sols-OTIS-Mock-AIME-2024.pdf
  title: OTIS Mock AIME 2024 Report — solutions and answer key (Evan Chen)
  trust: 0.95
- url: https://epoch.ai/benchmarks
  title: Epoch AI, Capabilities & benchmarking
  trust: 0.9
- url: https://huggingface.co/datasets/EpochAI/otis-mock-aime-24-25
  title: EpochAI/otis-mock-aime-24-25 — Hugging Face dataset (Apache-2.0)
  trust: 0.9
related:
- benchmark/aime
- benchmark/math-level-5
---

## What It Tests

Whether a model can solve **AIME-style competition problems** that are new and somewhat harder than the real AIME.

- **Source** — three OTIS Mock AIME exams: 2024, 2025 I and 2025 II, 15 problems each.
- **Authors** — students of the OTIS olympiad programme; Evan Chen runs the exam.
- **Difficulty** — between MATH Level 5 and FrontierMath, by Epoch AI's description.

## How It Scores

**Exact match** on an integer answer.

- **Extraction** — since September 2025 a model pulls out the final answer without seeing the key.
- **Check** — the extracted integer must equal the answer key.
- **Headline** — the share of the 45 problems solved.

## Format

Zero-shot. The prompt states the 000 to 999 answer range and asks for step-by-step work ending in "ANSWER: X". Image problems come with their TikZ or Asymptote source.

- **Data** — the exam PDFs and solution reports are public on Evan Chen's site; no licence is stated.

## Limitations

- **Grader change.** The earlier model scorer could mark blank answers correct; it was replaced in September 2025.
- **No images.** Diagrams are given only as drawing code (3 of the 45 problems).
- **Public problems.** Exams and solutions are posted online, so they can leak into training data.

## Example

From the OTIS Mock AIME 2024 solutions report on Evan Chen's site, Problem 1 (author Skyler Mao):

- **Problem** — Compute the number of real numbers x such that 0 < x ≤ 100 and x² = ⌊x⌋ · ⌈x⌉ (floor of x times ceiling of x).
- **Key idea** — every integer from 1 to 100 works (100 solutions), and each interval (n, n+1) for n = 1 to 99 has exactly one more, x = √(n(n+1)).
- **Answer** — **199**. The model must end with "ANSWER: 199"; the extracted integer must match the key exactly.

## How To Run It

Epoch AI runs this benchmark using its **Inspect AI task definition** over Evan Chen's OTIS Mock AIME exams.

- **Run guide** — [Epoch AI Inspect task gist](https://gist.github.com/tadamcz/faf4681e154be2e4c8a6579d67aca7d3): Inspect AI `@task` implementation, prompt template, and grader setup.
- **Task data** — [EpochAI/otis-mock-aime-24-25 on Hugging Face](https://huggingface.co/datasets/EpochAI/otis-mock-aime-24-25) (gated, Apache-2.0) and [Evan Chen's Mock AIME page](https://web.evanchen.cc/mockaime.html) for the original exam and solution PDFs.
- **Leaderboard** — [Epoch AI OTIS Mock AIME 2024-2025](https://epoch.ai/benchmarks/otis-mock-aime-2024-2025): scores, methodology, and log viewer.
