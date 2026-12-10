---
id: benchmark/humanitys-sixth-sense
type: benchmark
slug: humanitys-sixth-sense
schema_version: 4.0
title: Humanity's Sixth Sense
name: Humanity's Sixth Sense (HSS)
category: Multimodal
description: 'A Scale AI and Elorian benchmark of 522 human-written image and video tasks about what a scene implies but does not show, answered in free form and graded against rubrics.'
what_is_it: Humanity's Sixth Sense (HSS) is a benchmark for intuitive visual reasoning, the quick inferences people make about implicit temporal, spatial, social and abstract structure in images and videos (arXiv:2610.08966, October 2026; 29 authors led by Xingang Guo; Scale AI and Elorian, with UC Santa Cruz). It has 522 tasks, 288 on images and 234 on video clips (about 17.6 hours in total), grouped into four domains and eleven subdomains. Annotators wrote 3,466 tasks and only 15.1% survived three independent review rounds.
why_people_use_it: 'It targets a gap that perception benchmarks miss: models can read what is in a picture but struggle with what it implies, such as where a vehicle would go or whether someone can reach something. The paper reports that people reach 93.1% while the best model at launch scored 53.6%, so the benchmark has wide headroom. Removing the media drops the best model to 6.6%, which shows that the questions cannot be answered from text alone.'
examples:
- 'Image task (Spatial Reachability): ''How many people with white hair can touch the light pole without moving?'' Reference answer: no one, since everyone is too far away.'
method: Models answer in free form, not multiple choice, and an automated judge checks the answer against each rubric criterion of the task. A task counts as solved only if every criterion is met. The main judge is Claude-Opus-5; two other judges gave highly correlated scores (r of at least 0.98) and the paper reports no detectable self-preference. Results are pass@1, and an agentic setting with dynamic visual manipulation was also tested.
metric: 'Accuracy (pass@1): the share of the 522 tasks where the model''s answer meets every rubric criterion, as decided by the judge. The public leaderboard averages three attempts per task and shows a confidence interval.'
format: Image or video plus a text question, 0-shot, free-form answer graded by an LLM judge against 723 rubric criteria in total (a golden response is given per task).
limitations: 'Only the visual channel is tested: video has no audio or transcript. Scores depend on an LLM judge that may carry biases. Media comes from the public web (public domain, CC0, CC-BY or CC-BY-SA items), so contamination in training data cannot be fully ruled out. The paper''s launch figures (best model 53.6%) and the current leaderboard table (higher top scores from newer models, three attempts averaged) come from different snapshots and should not be mixed.'
citation: https://arxiv.org/abs/2610.08966
openness: open
openness_note: The 522-task dataset is public on Hugging Face under the MIT licence and the leaderboard page says its linked repository holds the model registry, evaluation prompts and grading prompts.
worked_examples:
- task_type: Spatial reachability (image)
  input: 'Image of a crowd standing at different distances from a street lamp. Question in the style of the dataset: ''How many people with white hair can touch the light pole without moving?'' The rubric has one criterion.'
  success:
    answer: No one with white hair can touch the pole without moving, since everyone is too far away.
    why: The answer states that nobody qualifies, which satisfies the single rubric criterion, so the task is solved.
  failure:
    answer: Counting the people with white hair in the picture and answering with that number, for example 'three people'.
    why: The answer counts visible people instead of judging reach from the layout, so the criterion that no one can touch the pole is not met.
  checks: Whether the model judges physical reach from the scene's geometry rather than just perceiving objects.
  scoring: LLM judge against the rubric; solved only if every criterion is met.
- task_type: Change and consequence (image)
  input: 'Image of a lifeguard vehicle on a beach with people on the sand. Question in the style of the dataset: ''If the lifeguard drove straight ahead along his current path, how many people would he be at risk of hitting if everyone remained in the same position?'''
  success:
    answer: No one would be hit, because the people on the sand lie between the vehicle and the water, outside its forward path.
    why: It reasons about the vehicle's path and the people's positions, matching the reference and its rubric criterion.
  failure:
    answer: Say that everyone on the beach is at risk because the vehicle is among many people.
    why: It reacts to crowd density instead of tracing the straight path, so the criterion (no one at risk) is missed.
  checks: Whether the model can project a moving object's future path in a still image.
  scoring: LLM judge against the rubric; solved only if every criterion is met.
- task_type: Social understanding (video)
  input: 'Video of a game show. Question in the style of the dataset: ''How many contestants of the game show are shown up close in the video?'' The reference separates contestants from the host and an assistant.'
  success:
    answer: One contestant is shown up close; the host and the assistant are also on screen but are not contestants.
    why: It identifies roles from visual cues and gives the count the rubric requires.
  failure:
    answer: Answer that three people are shown up close, counting the host and the assistant.
    why: It counts faces and ignores roles, so the rubric criterion for exactly one contestant is not met.
  checks: Whether the model infers social roles from what it sees, not only who is visible.
  scoring: LLM judge against the rubric; solved only if every criterion is met.
tags:
- multimodal
- vision
- video
- reasoning
- scale-ai
updated: '2026-12-10'
sources:
- url: https://arxiv.org/abs/2610.08966
  title: "Humanity's Sixth Sense: Benchmarking Intuitive Visual Reasoning in Multimodal Models (arXiv:2610.08966)"
  trust: 0.95
- url: https://arxiv.org/html/2610.08966v2
  title: Humanity's Sixth Sense paper, full text (arXiv HTML, v2)
  trust: 0.95
- url: https://labs.scale.com/leaderboard/hss
  title: Humanity's Sixth Sense — Scale Labs leaderboard and overview
  trust: 0.95
- url: https://huggingface.co/datasets/ScaleAI/HSS
  title: ScaleAI/HSS — Hugging Face dataset (522 tasks, MIT)
  trust: 0.9
related:
- benchmark/mmmu-pro
- benchmark/hle
---

## What It Tests

Whether a multimodal model can **infer what a scene implies**, not only what it shows.

- **Temporal and causal dynamics** — retrodiction, mechanistic causality, extrapolation.
- **Physical and spatial logic** — hidden and invisible things, affordance and feasibility, alien viewpoint, spatial reachability.
- **Social understanding** — theory of mind, social role, norm and power.
- **Abstract and contextual inference** — change and consequence, patterns and pareidolia.

Tasks avoid pure perception and specialist knowledge, and reviewers had to agree on each answer.

## How It Scores

A judge checks **every rubric criterion**; a task is solved only if all are met.

- **Judge** — Claude-Opus-5; two other judges agreed (r of at least 0.98).
- **Launch results** — humans (20 annotators) 93.1%; best model GPT-6-astra 53.6% at maximum reasoning effort; most of 25 models from eight vendors below 40%.
- **Weakest domain** — social understanding for most models.
- **Media removed** — the best model fell to 6.6%.
- **Agentic harnesses** — best result 59.3% (Codex with GPT-6-astra).

## Format

Image or video plus a question, answered **in free form** (no options to eliminate).

- **Size** — 522 tasks: 288 image, 234 video; 723 rubric criteria.
- **Fields** — prompt, golden response, rubric criteria, and evidence timestamps for video.
- **Leaderboard protocol** — three attempts averaged, high reasoning effort.

## Limitations

- **Vision only.** Video has no audio or transcript.
- **Judge bias.** An LLM judge decides every score.
- **Contamination.** Public-web media may sit in training data.
- **Snapshots differ.** Paper and leaderboard numbers are not directly comparable.

## Example

From the public dataset (`ScaleAI/HSS`, a spatial reachability image task):

- **Prompt** — "How many people with white hair can touch the light pole without moving?"
- **Reference answer** — no one, since everyone is too far away.
- **Rubric** — one criterion: the answer must say that no one with white hair could touch the pole without moving.

## How To Run It

Evaluation uses the public dataset and the makers' evaluation code.

- **Dataset** — [ScaleAI/HSS on Hugging Face](https://huggingface.co/datasets/ScaleAI/HSS): 522-task test split, MIT licence.
- **Leaderboard** — [Scale Labs HSS leaderboard](https://labs.scale.com/leaderboard/hss): scores, protocol, and the link to the evaluation repository with model registry, evaluation prompts and grading prompts.
- **Paper** — [arXiv:2610.08966](https://arxiv.org/abs/2610.08966): construction, judge study and results.
- **Submission** — the leaderboard page does not describe a submission process.
