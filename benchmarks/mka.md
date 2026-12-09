---
id: benchmark/mka
type: benchmark
slug: mka
schema_version: 4.0
title: MKA (Multimodal Knowledge Agent)
name: Multimodal Knowledge Agent (MKA)
category: Multimodal
description: A Google DeepMind benchmark of 200 professional tasks whose key information sits in visual files such as drawings and blueprints, graded against expert rubrics.
what_is_it: The Multimodal Knowledge Agent (MKA) benchmark, announced by Google DeepMind on 2026-11-10 and developed with Artificial Analysis, tests agents on visually heavy knowledge work. It has 200 evaluation tasks across 10 verticals and 83 occupations, built with domain experts such as architects, biologists, underwriters and data scientists. Each task pairs a realistic prompt with a bundle of multimodal input files and takes a seasoned professional about three to eight hours.
why_people_use_it: Google notes that most knowledge-work benchmarks can be solved with text alone; MKA makes the visual files load-bearing. Artificial Analysis runs the private 200-task set and publishes the leaderboard, and ten public tasks let anyone inspect the format.
examples:
- 'From the public example on Artificial Analysis'' page (Construction, Architect): produce a slide deck of at most 10 slides that audits five floor plans against two building sections and four elevations, reporting only mismatches and items that cannot be determined, with drawing crops as evidence; 12 input files.'
method: Agents run in the open-source Stirrup harness with a 250-turn limit, in a Linux sandbox with code execution, internet access, web search and page fetch, plus an image viewer for vision models. An agentic judge (named by Artificial Analysis) inspects the submitted files and final response in its own sandbox, without seeing the input files, and marks each rubric criterion satisfied or not. Google reports that domain experts agreed with the judge 96% of the time.
metric: Climb weighted satisfaction rate (Climb WSR), in percent. A task's WSR = weight of satisfied criteria / total weight of its criteria (weights 1 to 5). Authors tag each criterion Climb (harder) or Regression (baseline competence), and Climb WSR is the mean over tasks of WSR on Climb criteria.
format: 'Agentic: a workspace of input files and a prompt; the agent submits files and a final response. Each task has an expert rubric of about 70 yes/no checks weighted 75% on factual accuracy and 25% on visual design.'
limitations: The 200-task evaluation set is private to Artificial Analysis, so only the 10 public tasks can be inspected. Scores depend on the harness (Stirrup), the turn cap and the judge model. A run that submits no files and no final response scores 0. The benchmark was announced on 2026-11-10, so its track record is short.
citation: https://blog.google/innovation-and-ai/models-and-research/gemini-models/multimodal-knowledge-agent-benchmark/
openness: partly-open
openness_note: Ten tasks with their input files and rubrics are public on Hugging Face under Apache-2.0 and the Stirrup harness is open source, but the 200-task scored set is private and run only by Artificial Analysis.
worked_examples:
- task_type: Cross-checking drawings (construction)
  input: 'Prompt: you are a project architect; compare the supplied floor plans with the building sections and elevations and produce a short slide deck listing only the openings whose sizes or positions disagree between drawings, with drawing crops as evidence. Inputs: a bundle of drawing files.'
  success:
    answer: Opens each drawing, builds a table of every opening with its stated size on each sheet, reports the genuine mismatches by floor with crops, lists the ones it cannot determine separately, and keeps the deck within the slide limit.
    why: The judge finds the weighted factual criteria (each real mismatch named, no false ones, undeterminable items flagged) and the design criteria (legible crops, clear layout) satisfied, so the task's satisfaction rate is high.
  failure:
    answer: Skims the floor plans, reports the mismatches that are obvious from text labels, pads the deck with matching openings as 'verified', and uses no crops.
    why: It misses mismatches that need reading the drawings, includes content the task excluded, and lacks evidence crops, so many heavily weighted criteria fail.
  checks: Whether the agent actually reads dense visual files and cross-references them instead of working from surface text.
  scoring: 'Climb weighted satisfaction rate: weight of satisfied Climb criteria / total weight of Climb criteria for each task, in percent, averaged over tasks.'
- task_type: Reading a schematic (engineering)
  input: 'Prompt: you are an RF engineer; from the supplied circuit schematic and component datasheets, produce a spreadsheet of each filter stage with its cut-off frequency and flag any stage whose value is inconsistent with the stated 2.4 GHz target. Inputs: a schematic image and datasheet PDFs.'
  success:
    answer: Traces each stage on the schematic, reads the component values, computes cut-off frequencies in spreadsheet formulas, and flags the inconsistent stage with a short explanation.
    why: The judge inspects the file, finds correct values and live formulas, and finds the flagged stage matches the rubric, so the factual criteria are satisfied.
  failure:
    answer: Reads component values from the datasheets' typical examples rather than the schematic, computes plausible cut-offs, and flags no stage.
    why: The numbers do not come from the supplied drawing, so the criteria on correct values and on the inconsistent stage fail, and most of the weight is lost.
  checks: Whether the agent grounds its numbers in the visual input and computes them in a verifiable form.
  scoring: 'Climb weighted satisfaction rate: weight of satisfied Climb criteria / total weight of Climb criteria for each task, in percent, averaged over tasks.'
- task_type: Geospatial analysis report (science)
  input: 'Prompt: you are a GIS analyst; using the supplied map layers and a short brief, produce a two-page report with one annotated map showing which candidate sites lie outside the flood zone. Inputs: map files and a brief.'
  success:
    answer: Overlays the layers, identifies the candidate sites outside the flood zone, produces an annotated map with a legend, and writes a concise report that names each site and the evidence.
    why: Both the weighted accuracy criteria (right sites, right evidence) and the design criteria (readable annotated map) are met by the submitted files.
  failure:
    answer: Writes a fluent report that names sites from the brief without overlaying the layers, and attaches an unannotated screenshot of one layer.
    why: Without the overlay the site selection is unsupported, so the accuracy criteria fail, and the unannotated map misses the design criteria.
  checks: Whether the agent performs the spatial analysis on the supplied files and presents it visually.
  scoring: 'Climb weighted satisfaction rate: weight of satisfied Climb criteria / total weight of Climb criteria for each task, in percent, averaged over tasks.'
tags:
- multimodal
- agent
- knowledge-work
- documents
- google-deepmind
updated: '2026-12-09'
sources:
- url: https://github.com/ArtificialAnalysis/Stirrup
  title: ArtificialAnalysis/Stirrup — open-source agent framework used to run MKA (MIT)
  trust: 0.9
- url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/multimodal-knowledge-agent-benchmark/
  title: Introducing the Multimodal Knowledge Agent benchmark (Google DeepMind blog)
  trust: 0.95
- url: https://artificialanalysis.ai/evaluations/mka
  title: MKA benchmark — Artificial Analysis evaluation page
  trust: 0.9
- url: https://artificialanalysis.ai/methodology/intelligence-benchmarking
  title: Artificial Analysis Intelligence Benchmarking Methodology (MKA)
  trust: 0.85
- url: https://huggingface.co/datasets/google/multimodal-knowledge-agent
  title: google/multimodal-knowledge-agent — 10 public tasks (Apache-2.0)
  trust: 0.9
related:
- leaderboard/artificial-analysis
---

## What It Tests

Whether an agent can **read visually dense files and produce professional deliverables**.

- **Verticals** — 10 in all; the public card names Business, Construction, Education, Engineering, Finance, Law and government, Logistics and mapping, Science, and Software and data.
- **Visual inputs** — load-bearing visual files such as architectural CAD blueprints.
- **Deliverables** — work such as slide decks, reports and spreadsheets.

## How It Scores

An **agentic judge** checks each weighted rubric criterion against the submitted files.

- **WSR** — weight of satisfied criteria / total weight, per task; weights run 1 to 5.
- **Climb vs Regression** — Climb criteria are harder; Regression checks baseline competence.
- **Headline** — Climb WSR, the mean over tasks.
- **Judge agreement** — Google reports 96% agreement with domain experts.

## Format

Each task has a prompt, a workspace of input files and an expert rubric of about 70 yes/no checks, weighted **75% factual accuracy, 25% visual design**.

- **Harness** — open-source Stirrup, 250-turn limit, code, internet, search, fetch and an image tool.
- **Public tasks** — each folder holds `metadata.json` (prompt, vertical, role), `rubrics.json` and the `input/` files.

## Limitations

- **Private set.** Only 10 tasks are public; the 200-task set is held by Artificial Analysis.
- **Setup-dependent.** Harness, turn cap and judge model affect results.
- **Young benchmark.** Announced on 2026-11-10, so the track record is short.

## Example

From the public example on Artificial Analysis' MKA page, closely paraphrased (**Construction** vertical, role Architect):

- **Task** — build a slide deck of at most 10 slides that audits **five floor plans** against two building sections and four elevations for coordination problems.
- **Scope** — every exterior door and window opening, with its elevation representation, floor band and written width.
- **Output** — only mismatches and "cannot determine" findings, organised by floor and supported by crops from the drawings.
- **Inputs** — 12 files.

## How To Run It

The scored 200-task set is private: Artificial Analysis runs it for submitted models, and the maker publishes 10 tasks and the harness.

- **Run guide** — [Google DeepMind announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/multimodal-knowledge-agent-benchmark/): the public tasks are for inspecting the format and testing your own agents.
- **Framework docs** — [Stirrup](https://github.com/ArtificialAnalysis/Stirrup): the open-source agent framework Artificial Analysis uses to run every task.
- **Task data** — [google/multimodal-knowledge-agent on Hugging Face](https://huggingface.co/datasets/google/multimodal-knowledge-agent): 10 public tasks with prompts, rubrics and input files (Apache-2.0).
- **Leaderboard** — [Artificial Analysis MKA page](https://artificialanalysis.ai/evaluations/mka): scores and the public example task; no submission process is described.
