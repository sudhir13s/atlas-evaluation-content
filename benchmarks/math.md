---
id: benchmark/math
type: benchmark
slug: math
schema_version: 4.0
title: MATH
name: MATH
category: Math & Logic
description: 12,500 competition mathematics problems in seven subjects, each with a step-by-step solution and a final boxed answer.
what_is_it: 'MATH (Mathematics Aptitude Test of Heuristics) was introduced by Hendrycks et al. (2021). It has 12,500 competition mathematics problems, 7,500 for training and 5,000 for test, each with a step-by-step solution. The seven subjects are Prealgebra, Algebra, Number Theory, Counting and Probability, Geometry, Intermediate Algebra and Precalculus. Each problem is tagged with a difficulty level from 1 to 5 following Art of Problem Solving (AoPS): early AMC 8 problems are often level 1, AIME problems level 5.'
why_people_use_it: Each problem has a full step-by-step solution and a single final answer, so a model's answer can be checked automatically, and the difficulty levels and subjects show where a model breaks down.
examples:
- 'From the paper''s Figure 1: Tom has a red marble, a green marble, a blue marble and three identical yellow marbles. How many different groups of two marbles can Tom choose? (answer: 7)'
method: The model generates a solution ending in a final answer inside \boxed{}, which is extracted and compared with the reference answer after normalisation (equivalent forms such as \frac{x}{y} and x/y match; units and spaces are ignored).
metric: Accuracy = test problems whose normalised boxed answer exactly matches the reference / total test problems, in percent.
format: Free response with a boxed final answer; zero-shot or few-shot.
limitations: Answer checking needs expression normalisation (for example 1/2 versus 0.5), so extraction and equivalence rules change scores between harnesses. Subsets used in reports, such as the level-5 problems, are not comparable with the full test set; MATH Level 5 has its own record.
citation: https://arxiv.org/abs/2103.03874
openness: open
openness_note: The 12,500 problems with solutions, levels and subjects are public, linked from the official MIT-licensed repository to a Hugging Face copy, and the boxed-answer check can be rerun by anyone.
worked_examples:
- task_type: Number theory (perfect squares)
  input: Find the number of positive integers n <= 1000 such that 15n is a perfect square.
  success:
    answer: '8'
    why: '15 = 3*5, so n must supply the missing factors: n = 15m^2, giving 15n = (15m)^2. Then 15m^2 <= 1000 requires m^2 <= 66.7, so m <= 8, i.e. 8 values.'
  failure:
    answer: '9'
    why: Rounded sqrt(66.7) up to 9, including m = 9, but 15 * 9^2 = 1215 > 1000, so that boundary case does not qualify (off-by-one on the boundary).
  checks: The algebraic insight n = 15m^2 plus a correct integer bound, where an off-by-one on the boundary over-counts.
  scoring: Accuracy on the final answer under mathematical-equivalence checking.
- task_type: Algebra (absolute-value equation)
  input: Find the sum of all real solutions to x^2 - 5|x| + 6 = 0.
  success:
    answer: '0'
    why: 'Let u = |x| >= 0: u^2 - 5u + 6 = 0 gives u = 2 or u = 3, so x = ±2, ±3. By symmetry the four roots sum to 0.'
  failure:
    answer: '5'
    why: Solved only the x >= 0 branch, taking x = 2 and x = 3 and summing to 5, dropping the negative roots that the absolute value also allows.
  checks: Recognizing that |x| yields both signs, so every positive root has a negative twin.
  scoring: Accuracy on the final answer under mathematical-equivalence checking.
- task_type: Number theory (divisor counting)
  input: How many positive divisors does 360 have?
  success:
    answer: '24'
    why: 360 = 2^3 * 3^2 * 5^1, so the divisor count is (3+1)(2+1)(1+1) = 24.
  failure:
    answer: '6'
    why: Multiplied the exponents directly (3 * 2 * 1 = 6), forgetting the +1 on each exponent in the divisor-count formula.
  checks: Applying the (e_i + 1) product formula for the number of divisors.
  scoring: Accuracy on the final answer under mathematical-equivalence checking.
- task_type: Counting / probability
  input: Two fair six-sided dice are rolled. What is the probability that the sum is 7? Express your answer as a common fraction.
  success:
    answer: 1/6
    why: 'Of 36 equally likely ordered outcomes, 6 give a sum of 7: (1,6),(2,5),(3,4),(4,3),(5,2),(6,1). So 6/36 = 1/6.'
  failure:
    answer: 1/12
    why: Counted the unordered pairs {1,6},{2,5},{3,4} as only 3 outcomes, giving 3/36 = 1/12, ignoring that (1,6) and (6,1) are distinct rolls.
  checks: Treating the two dice as distinguishable so ordered outcomes are counted.
  scoring: Accuracy on the final answer under mathematical-equivalence checking.
- task_type: Geometry (circle)
  input: A circle has area 36*pi. What is its circumference? Express your answer in terms of pi.
  success:
    answer: 12*pi
    why: pi*r^2 = 36*pi gives r^2 = 36, so r = 6; circumference = 2*pi*r = 12*pi.
  failure:
    answer: 72*pi
    why: Set the radius equal to the area coefficient (r = 36 instead of solving r^2 = 36), giving circumference 2*pi*36 = 72*pi — confusing r with r^2.
  checks: Solving r^2 = 36 for r before applying the circumference formula.
  scoring: Accuracy on the final answer under mathematical-equivalence checking.
tags:
- math
- competition
- reasoning
- chain-of-thought
updated: '2026-12-09'
sources:
- url: https://arxiv.org/abs/2103.03874
  title: Measuring Mathematical Problem Solving With the MATH Dataset (Hendrycks et al., 2021)
  trust: 0.95
- url: https://ar5iv.labs.arxiv.org/html/2103.03874
  title: MATH paper, full text (ar5iv)
  trust: 0.95
- url: https://github.com/hendrycks/math
  title: hendrycks/math — official repository (MIT licence, dataset download link)
  trust: 0.9
- url: https://huggingface.co/datasets/qwedsacf/competition_math
  title: competition_math — Hugging Face copy linked from the official repository (12,500 rows, MIT)
  trust: 0.9
- url: https://github.com/EleutherAI/lm-evaluation-harness/tree/main/lm_eval/tasks/hendrycks_math
  title: EleutherAI lm-evaluation-harness — Hendrycks MATH task
  trust: 0.9
related:
- benchmark/gsm8k
- benchmark/aime
- benchmark/math-level-5
---

## What It Tests

**Competition mathematics**: choosing a strategy and reaching an exact answer across seven subjects.

- **Makers** — Hendrycks, Burns, Kadavath, Arora, Basart, Tang, Song and Steinhardt (2021).
- **Size** — 12,500 problems: **7,500 training, 5,000 test**.
- **Subjects** — Prealgebra, Algebra, Number Theory, Counting and Probability, Geometry, Intermediate Algebra, Precalculus.

## How It Scores

**Accuracy** = test problems whose boxed answer matches the reference / 5,000.

- **Normalisation** — equivalent forms count as equal (for example `\frac{x}{y}` and `x/y`); units and spaces are ignored.
- **Difficulty levels** — 1 to 5, following AoPS; results are often broken down by level and subject.

## Format

The model writes a solution ending in `\boxed{...}`, the LaTeX command that marks the final answer; the harness extracts and compares it.

- **Fields** — each problem carries its text, a step-by-step solution, a level and a subject.
- **Data** — linked from the official repository (MIT licence) to a Hugging Face copy.

## Limitations

- **Answer checking.** Extraction and equivalence rules move scores.
- **Subsets.** Level-5 or other subsets are not comparable with the full test set.

## Example

From the paper's Figure 1, closely paraphrased:

- **Problem** — Tom has a red marble, a green marble, a blue marble and three identical yellow marbles. How many different groups of two marbles can Tom choose?
- **Working** — two yellows give 1 group; two different colours among the 4 colours give C(4,2) = 6 groups.
- **Answer** — `\boxed{7}`. An answer of 15, which treats the yellow marbles as distinct, scores wrong.

## How To Run It

The maker publishes dataset loaders and boxed-answer evaluation code in **hendrycks/math**, with no single maintained official CLI runner.

- **Run guide** — [hendrycks/math](https://github.com/hendrycks/math): reference evaluation scripts and LaTeX answer-normalization utilities.
- **Task data** — [qwedsacf/competition_math on Hugging Face](https://huggingface.co/datasets/qwedsacf/competition_math): 12,500 MIT-licensed problems linked from the official repository.
- **Paper** — [arXiv:2103.03874](https://arxiv.org/abs/2103.03874).
- **Common runner** — [lm-evaluation-harness task](https://github.com/EleutherAI/lm-evaluation-harness/tree/main/lm_eval/tasks/hendrycks_math): third-party harness most labs use.
