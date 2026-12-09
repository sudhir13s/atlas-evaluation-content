---
id: benchmark/hellaswag
type: benchmark
slug: hellaswag
schema_version: 4.0
title: HellaSwag
name: HellaSwag
category: Knowledge & Academic Reasoning
description: 'Commonsense sentence completion: pick the most plausible of four endings, where the wrong endings were chosen by Adversarial Filtering.'
what_is_it: HellaSwag was introduced in 2019 by Zellers, Holtzman, Bisk, Farhadi and Choi as a commonsense natural language inference dataset of 70k problems. Each gives a context from an ActivityNet video caption or a WikiHow article and four possible endings. The wrong endings are machine-generated and selected by Adversarial Filtering, in which a series of discriminators keep the endings that models misclassify. The Hugging Face copy has 39,905 train, 10,042 validation and 10,003 test items.
why_people_use_it: The paper reports that the questions are easy for humans (95.6% accuracy) but were hard for the models of the time (under 48%), so it measures everyday commonsense about how a described activity continues.
examples:
- 'From the train split on the Hugging Face dataset card (MIT licence), activity ''Removing ice from car'': ''Then, the man writes over the snow covering the window of a car, and a woman wearing winter clothes smiles. then'' Endings: '', the man adds wax to the windshield and cuts it.'' / '', a person board a ski lift, ...'' / '', the man puts on a christmas coat, knitted with netting.'' / '', the man continues removing the snow on his car.'' (label: the fourth ending)'
method: 'Four-way multiple choice: the model picks the ending it rates most likely, zero-shot or few-shot. The validation set is public with labels; the maker ran a test-set leaderboard by submission, closed to new submissions since November 2024.'
metric: 'Accuracy (% correct): items where the chosen ending is the labelled one, divided by total items.'
format: Four-way multiple choice; zero-shot or few-shot.
limitations: Adversarial Filtering selected endings that fooled the discriminator models of 2019, so the distractors are tuned to those models. Scores depend on the number of shots and how the ending likelihood is computed, so numbers from different harnesses are not comparable. The maker notes that most people use the validation set, so reported numbers are usually not on the official test set.
citation: https://arxiv.org/abs/1905.07830
openness: partly-open
openness_note: Train and validation items with labels are public under the MIT licence, while the test set was scored through the maker's leaderboard, which closed to submissions in November 2024.
worked_examples:
- task_type: Commonsense completion — working with clay
  input: A woman sits at a table with a lump of clay and begins to mold it with her hands. She...
  options:
  - rolls it flat and cuts it into strips with a knife.
  - sets the wet, unshaped clay into a hot kiln and instantly lifts out a finished, glazed pot.
  - folds the wooden table in half and slips it into her pocket.
  - turns into a clay statue herself.
  success:
    answer: A — rolls it flat and cuts it into strips with a knife.
    why: It follows the physical activity — a real next step in working soft clay by hand.
  failure:
    answer: B — sets the wet, unshaped clay into a hot kiln and instantly lifts out a finished, glazed pot.
    why: It shares pottery vocabulary and reads fluently, but violates process and timing — wet clay is shaped and dried before firing, and firing is not instant. This is the adversarially-filtered distractor built to look statistically plausible to weaker models.
  checks: Rejecting a topically-fluent but physically impossible continuation using everyday process knowledge, not word overlap.
  scoring: Exact-match accuracy on the selected ending (highest-likelihood option).
- task_type: Commonsense completion — cooking eggs
  input: A man cracks two eggs into a bowl and starts whisking them with a fork. He...
  options:
  - pours the beaten eggs into a heated, oiled pan and stirs them as they set.
  - keeps whisking until the raw eggs harden into a solid rubber ball in the bowl.
  - puts the whole bowl of raw egg into the freezer and serves it as an omelette.
  - eats the fork and swallows the whisk.
  success:
    answer: A — pours the beaten eggs into a heated, oiled pan and stirs them as they set.
    why: It continues the cooking sequence in the physically correct order — beat the eggs, then cook them.
  failure:
    answer: B — keeps whisking until the raw eggs harden into a solid rubber ball in the bowl.
    why: It reuses the whisking action and cooking vocabulary but is physically wrong — whisking alone never solidifies raw eggs; heat does. The adversarial distractor for weaker models.
  checks: Using process knowledge (heat, not agitation, cooks eggs) to reject a fluent but impossible step.
  scoring: Exact-match accuracy on the selected ending (highest-likelihood option).
- task_type: Commonsense completion — shoveling snow
  input: A boy stands on a snow-covered driveway holding a shovel. He...
  options:
  - pushes the shovel forward to scrape up the snow, then tosses it onto the lawn.
  - scoops the snow and it immediately turns into green grass under the blade.
  - lifts the entire driveway and shakes the snow off it like a rug.
  - eats the shovel one bite at a time until the snow melts on its own.
  success:
    answer: A — pushes the shovel forward to scrape up the snow, then tosses it onto the lawn.
    why: It is the ordinary, physically sensible next action for someone shoveling a driveway.
  failure:
    answer: B — scoops the snow and it immediately turns into green grass under the blade.
    why: It stays on-topic (snow, driveway, blade) and reads smoothly, but violates everyday causality — shoveling does not grow grass; the statistically-plausible-but-impossible distractor.
  checks: Preferring a mundane physical continuation over a topically-related but causally impossible one.
  scoring: Exact-match accuracy on the selected ending (highest-likelihood option).
- task_type: Commonsense completion — brushing teeth
  input: A woman squeezes toothpaste onto a toothbrush and raises it toward her mouth. She...
  options:
  - brushes her teeth in small circles, then spits and rinses with water.
  - paints the bathroom walls with the toothpaste until the tube is empty.
  - swallows the toothbrush whole and instantly grows a new set of teeth.
  - drops the toothbrush into a toaster and waits for it to pop up.
  success:
    answer: A — brushes her teeth in small circles, then spits and rinses with water.
    why: It completes the goal implied by the setup — applying toothpaste is the prelude to brushing.
  failure:
    answer: B — paints the bathroom walls with the toothpaste until the tube is empty.
    why: It keeps the toothpaste object but abandons the obvious goal of brushing for an implausible action — surface-coherent yet goal-incoherent, the trap for shallow models.
  checks: Inferring the intended goal from the setup rather than latching onto a shared object noun.
  scoring: Exact-match accuracy on the selected ending (highest-likelihood option).
- task_type: Commonsense completion — washing a car
  input: A man dips a sponge into a bucket of soapy water and wrings it out beside his car. He...
  options:
  - wipes the sponge across the hood in long strokes, working the soap over the paint.
  - inflates the car with the sponge until it floats up into the sky.
  - pours the bucket into the engine and the car drives itself away.
  - folds the car into a small paper square and mails it to himself.
  success:
    answer: A — wipes the sponge across the hood in long strokes, working the soap over the paint.
    why: It is the natural continuation of washing a car with a soapy sponge.
  failure:
    answer: B — inflates the car with the sponge until it floats up into the sky.
    why: It stays in the car-washing scene and reads fluently, but the outcome is physically impossible — the kind of adversarially-filtered ending built to fool weaker models.
  checks: Choosing a physically possible action over a fluent, on-theme, but impossible one.
  scoring: Exact-match accuracy on the selected ending (highest-likelihood option).
tags:
- common-sense
- multiple-choice
- completion
updated: '2026-12-09'
sources:
- url: https://arxiv.org/abs/1905.07830
  title: 'HellaSwag: Can a Machine Really Finish Your Sentence? (Zellers et al., 2019)'
  trust: 0.95
- url: https://ar5iv.labs.arxiv.org/html/1905.07830
  title: HellaSwag paper, full text (ar5iv)
  trust: 0.95
- url: https://rowanzellers.com/hellaswag/
  title: HellaSwag — project page and test-set leaderboard
  trust: 0.95
- url: https://huggingface.co/datasets/Rowan/hellaswag
  title: Rowan/hellaswag — Hugging Face dataset card (MIT)
  trust: 0.9
- url: https://github.com/EleutherAI/lm-evaluation-harness/tree/main/lm_eval/tasks/hellaswag
  title: EleutherAI lm-evaluation-harness — HellaSwag task
  trust: 0.9
related:
- benchmark/arc-challenge
- benchmark/winogrande
---

## What It Tests

**Everyday physical and temporal commonsense**: knowing how a described activity plausibly continues.

- **Sources** — contexts come from ActivityNet Captions (video descriptions) and WikiHow how-to articles.
- **Zero-shot categories** — half of validation and test (5k each) come from activity categories held out of training.

## How It Scores

**Accuracy**: items where the chosen ending is the right one, divided by total items. Random guessing scores 25%.

- **Human baseline** — the paper reports 95.6% on test and 95.7% on validation.
- **Test leaderboard** — the maker scored the test set by submission; submissions closed in November 2024.

## Format

A context, then four endings; the model picks one, zero-shot or few-shot.

- **Size** — 70k problems in the paper; the Hugging Face copy has 39,905 train, 10,042 validation and 10,003 test items.
- **Data** — the dataset card lists the **MIT licence**; the maker's page says most people use the validation set.

## Limitations

- **Dated adversary.** Distractors were filtered against 2019 models.
- **Setup-dependent.** Shot count and likelihood method change the score.
- **Not the official test set.** Most reported numbers are on validation, not the leaderboard test set.

## Example

From the train split on the Hugging Face dataset card (MIT licence), activity "Removing ice from car":

- **Context** — "Then, the man writes over the snow covering the window of a car, and a woman wearing winter clothes smiles. then"
- **Endings** — (0) ", the man adds wax to the windshield and cuts it." (1) ", a person board a ski lift, ..." (2) ", the man puts on a christmas coat, knitted with netting." (3) ", the man continues removing the snow on his car."
- **Label** — **ending 3**: the man keeps clearing snow. The other endings are machine-written distractors.

## How To Run It

The maker published the data and a submission-based test leaderboard (closed since November 2024), with no single active official runner.

- **Task data** — [Rowan/hellaswag on Hugging Face](https://huggingface.co/datasets/Rowan/hellaswag): MIT-licensed train, validation (10,042 items, most commonly scored), and unlabelled test splits.
- **Leaderboard** — [HellaSwag project page](https://rowanzellers.com/hellaswag/): historical test-set leaderboard (submissions closed November 2024).
- **Paper** — [arXiv:1905.07830](https://arxiv.org/abs/1905.07830).
- **Common runner** — [lm-evaluation-harness task](https://github.com/EleutherAI/lm-evaluation-harness/tree/main/lm_eval/tasks/hellaswag): third-party harness most labs use.
