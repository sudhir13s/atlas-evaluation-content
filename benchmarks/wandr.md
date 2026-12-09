---
id: benchmark/wandr
type: benchmark
slug: wandr
schema_version: 4.0
title: WANDR
name: WANDR (Wide ANd Deep Research)
category: Agent & Tool Use
description: A Perplexity benchmark of 500 data-collection tasks in which a research agent must find many items and back each with cited evidence.
what_is_it: WANDR, short for Wide ANd Deep Research, evaluates research agents that must search wide and deep. Perplexity Research published it on 14 July 2026 with 500 public task packages. Breadth is the number of members an agent must find, and depth is the number of records required per member. The median task asks for 50 members at 4 records each, or 245 records in total. The agent must build a collection and support every record with a cited page.
why_people_use_it: A fixed answer key is expensive to build and goes stale for open-ended research questions. WANDR grades each submitted claim against the evidence the agent cites, which makes failures traceable to discovery, enrichment, identity handling, page qualification or evidence extraction. The tasks and grading harness are public under Apache-2.0, so results can be rerun.
examples:
- 'From Perplexity''s write-up, task ceo_cfo_appointments: ''Find at least 70 US-based companies with a CEO or CFO appointment first announced between March 1 and April 30, 2026.'''
method: 'A grading pipeline normalises each system''s output (solve), fetches every cited page and retries broken fetches in a browser (fetch), has a judge resolve identities and evaluate every record (judge), then rolls verdicts up into task-level precision, recall and F1 (score). Grading is reference-free: no answer key is used.'
metric: Precision (quality of what was submitted), recall (quality-adjusted completion against the requested volume, with shortfalls counted as zero) and F1, the harmonic mean of the two. Each comes in a soft version, which gives partial credit for incomplete members, and a hard version, which counts only members whose full required set of records is correct.
format: 'Open-ended web research: a request for a large collection, with records and cited sources as the output.'
limitations: Grading depends on re-fetching live pages and on a judge model, so pages that change or disappear can affect results; the write-up does not name the judge model. Perplexity built the benchmark and also competes on it with its own system. Some comparisons in the write-up cover subsets (a 45-task effort comparison; diagnostics for 350 tasks for one system). Anthropic's release cites a 'relaxed score' for WANDR without defining it, a different measure from the hard F1 in Perplexity's write-up, so cite which score a number is.
citation: https://www.perplexity.ai/hub/blog/wandr-benchmark-evaluating-research-agents-that-must-search-wide-and-deep
openness: open
openness_note: The 500 tasks, their source configs and the evaluation harness are public in the perplexityai/wandr repository under the Apache-2.0 licence, and grading needs no hidden answer key.
worked_examples:
- task_type: Wide collection with cited evidence (company events)
  input: 'Request: ''Find at least 40 US-based companies that announced a new chief financial officer between January 1 and February 28, 2026, and for each give the executive''s name and the announcement date, with a cited page.'' The agent has web search and page fetching.'
  success:
    answer: Search press releases and filings broadly, collect 40 or more distinct companies, record name and date for each, and cite the announcement page that states both.
    why: Each record is supported by its cited page, so the judge confirms it; the volume meets the request, so recall is not cut by a shortfall.
  failure:
    answer: Return 40 companies from a few news roundups, where some dates come from memory or from articles that only mention the appointment in passing.
    why: The grader fetches every cited page and rejects records the page does not support, so precision drops and weak members fail the hard score.
  checks: Whether the agent can discover many items and back each one with evidence that holds up when the page is re-fetched.
  scoring: 'Precision, recall and F1 per task, in soft and hard versions; the hard version counts only members whose full record set is correct.'
- task_type: Deep records per member
  input: 'Request: ''For each of 25 open-source database projects, give the licence, the latest release version and its release date, and the project''s repository URL, each with a cited page.'''
  success:
    answer: Identify 25 projects, then for each open the repository or release page and record all four fields, citing the pages that show each value.
    why: Every member has its complete record set supported by sources, so it counts under both soft and hard scoring.
  failure:
    answer: Find all 25 projects but fill the release date from a package index summary and leave the licence blank for several.
    why: Members with incomplete or unsupported records earn only partial soft credit and nothing under the hard version.
  checks: Whether the agent enriches every discovered member to full depth instead of stopping at names.
  scoring: 'Soft F1 gives partial credit for incomplete members; hard F1 counts only fully correct members.'
- task_type: Identity handling (duplicate entities)
  input: 'Request: ''List at least 30 distinct startups that raised a Series A in March 2026.'' Several sources name the same company under slightly different names, such as a brand and a legal entity.'
  success:
    answer: Merge the brand and legal-entity names into one member, keep a single record with a source for the round, and continue searching until 30 distinct companies are reached.
    why: The judge resolves identities, finds 30 distinct members and no duplicates, so precision and recall both hold.
  failure:
    answer: Count each name variant as a separate startup to reach 30 quickly.
    why: The identity step collapses the duplicates, so the true distinct count falls short of 30 and the shortfall is counted as zero in recall.
  checks: Whether the agent deduplicates entities rather than padding the list.
  scoring: 'Precision, recall and F1 per task; recall counts any shortfall against the requested volume as zero.'
tags:
- agent
- research
- web-search
- citations
- perplexity
updated: '2026-12-09'
sources:
- url: https://www.perplexity.ai/hub/blog/wandr-benchmark-evaluating-research-agents-that-must-search-wide-and-deep
  title: 'WANDR Benchmark: Evaluating Research Agents That Must Search Wide and Deep (Perplexity)'
  trust: 0.95
- url: https://github.com/perplexityai/wandr
  title: perplexityai/wandr — tasks and harness (Apache-2.0)
  trust: 0.9
- url: https://arxiv.org/abs/2608.14747
  title: 'WANDR: A Benchmark for Wide and Deep Research (arXiv:2608.14747)'
  trust: 0.9
- url: https://www.anthropic.com/claude-fable-and-mythos-5-2
  title: Introducing Claude Fable 5.2 and Claude Mythos 5.2 (Anthropic, WANDR relaxed score)
  trust: 0.8
---

## What It Tests

Whether a research agent can **find large sets of items and prove each one**.

- **Wide** — many members to discover (median 50).
- **Deep** — several records per member (median 4).
- **Evidence** — each record must be supported by a cited page.

## How It Scores

**Reference-free, evidence-verified grading** in four steps:

| Step | What happens |
|---|---|
| Solve | The system's output is normalised |
| Fetch | Every cited page is retrieved; broken fetches are retried in a browser |
| Judge | A judge resolves identities and checks every record |
| Score | Verdicts roll up into precision, recall and F1 per task |

- **Soft** — partial credit for incomplete members.
- **Hard** — only members whose full required set of records is correct count.
- **Diagnosis** — a soft-to-hard drop shows partial progress without full completion.

## Format

500 tasks; the median asks for 50 members with 4 records each (245 records). The output is a list of records with cited pages.

- **Repository** — `perplexityai/wandr`: editable task sources in `reference/wandr_tasks/`, generated Harbor task packages in `datasets/wandr/`, **Apache-2.0**.
- **Third-party pages** — cited source material stays under its own terms.

## Limitations

- **Live pages.** Grading re-fetches cited pages, which can change.
- **Judge model.** Identity and record checks use a model the write-up does not name.
- **Vendor interest.** Perplexity's own system is among those compared.
- **Score variants.** Anthropic cites an undefined 'relaxed score' that differs from hard F1.

## Example

From Perplexity's write-up, the task `ceo_cfo_appointments` begins:

> "Find at least 70 US-based companies with a CEO or CFO appointment first announced between March 1 and April 30, 2026."

- **Breadth** — at least 70 companies (members).
- **Depth** — each company needs the task's required records, each backed by a cited page.
- **Grading** — the grader opens every cited page and checks that it supports the record; recall counts any shortfall below 70 as zero.

## How To Run It

WANDR runs on **Harbor** through the maker's `./scripts/wandr` wrapper in the repository.

- **Run guide** — [WANDR README, Quick Start and Run Configs](https://github.com/perplexityai/wandr): setup, a smoke run, validation and the full config. The README warns that a full run uses paid provider calls and Harbor sets no spending cap.
- **Task data** — [perplexityai/wandr](https://github.com/perplexityai/wandr): task sources in `reference/wandr_tasks/` and Harbor packages in `datasets/wandr/`.
- **Paper** — [WANDR: A Benchmark for Wide and Deep Research (arXiv 2608.14747)](https://arxiv.org/abs/2608.14747).
