# Changelog

All notable changes to `ai-evaluation-content`. Grouped by schema version / release. Follows
[Keep a Changelog](https://keepachangelog.com/) conventions.

## [Unreleased]

### Benchmark section `How To Run It` (optional, no record change required)

- **Added** the optional `## How To Run It` section to `benchmark`, placed after `Example`. It
  links the maker's own run guide, framework docs, task data and leaderboard, so the commands a
  reader needs stay with the maker and never go stale here. Benchmarks with no public run guide
  leave it out. The schema version is unchanged because no frontmatter contract changed.

### Shared `provenance` definition (no record change)

- **Added** `provenance` to `schema/_shared.schema.json`, the same definition in every atlas
  content repository, for model-written text. No type here refers to it: no job writes the
  text of an evaluation record. The schema version is unchanged because no type's contract
  changed.

### Schema 4.0 (strict schemas, a real version; breaking for a reader of the removed fields)

All 152 records were brought to the version by the consumer's
`atlas migrate evaluation-restructure`. No field of a record moved; every record is now written
by the one writer, so `updated` is a quoted date in every file.

- **Changed** `schema_version` to a constant of each schema (`4.0`); a record with any other
  value is refused. The records said `1.0`, `2.0`, `2.1`, `3.0` or `3.1`.
- **Changed** to strict: no unknown field at the top level of `benchmark` and
  `evaluation-dataset` (the other four already were), in `sources[]` or inside a worked example.
- **Changed** `leaderboard.update_cadence` to an enum of the values in use: `Irregular`,
  `Retired`, `Not stated`.
- **Removed** fields no record held: `benchmark.saturation`, `leaderboard.data_licence` and
  `score-sheet.scores[].note`.
- **Kept** `benchmark.openness_note` (95 records): each is a sourced sentence that holds facts
  the record states nowhere else.
- **Kept** as written: `benchmark.metric` (a sentence on all 95, not the name of an
  `evaluation-metric` record) and `related` (a record lists what its author chose; a consumer
  that wants both directions reads the incoming links too).

### Schema 3.2 (who produced a score; additive)

- **Added** optional `reported_by` (`independent`, `maker`, `leaderboard`) per score in
  `score-sheet.schema.json`, the template and CONVENTIONS. `independent` is a third-party re-run,
  `maker` the maker's own published figure, `leaderboard` a value read from a public leaderboard
  that does not say who ran it. Optional fields loosen nothing, so existing sheets stay valid;
  a missing `reported_by` reads from `self_reported` (true is `maker`, false is `independent`).
- **Changed** the six MTEB scores in `bge-m3`, `embeddinggemma-2` and `embeddinggemma-300m` set
  `reported_by: leaderboard`: the MTEB leaderboard does not say who ran a model.

### Content (embedding benchmarks)

- **Added** the benchmark category "Embeddings & Retrieval" to the `category` enum of
  `benchmark.schema.json`, for benchmarks that score text embedding models. Adding a value
  loosens the rule, so the schema stays at 3.1 and existing records stay valid.
- **Added** three `benchmark` records from the Massive Text Embedding Benchmark (MTEB):
  `mteb-eng-v2`, `mteb-multilingual-v2` and `longembed`, each checked against its paper and the
  benchmark definitions in the `mteb` package. Their scores are copied from the MTEB leaderboard
  by `evals-sync`.

### Schema 3.1 (benchmark openness; additive)

- **Added** optional `openness` (`open`, `partly-open`, `closed`) and `openness_note` (one sourced
  sentence: what is public and what is not) to `benchmark.schema.json`, the template and
  CONVENTIONS. Optional fields loosen nothing, so existing records stay valid.
- **Changed** every `benchmark` record sets both fields from its maker's own paper, page or
  repository, and moves to `schema_version: 3.1`.

### Content (leaderboard accuracy pass)

- **Changed** the seven `leaderboard` records, each checked against the board's own site: who
  runs it, what it ranks, how it updates and what is public. `update_cadence` is now a short value
  ("Irregular", "Not stated" or "Retired") with the detail in the body, and card text carries no
  Markdown.
- **Changed** `chatbot-arena-lmarena` follows the board's rename to Arena (arena.ai, Arena
  Intelligence Inc.); `huggingface-open-llm-leaderboard` is marked retired (March 2025);
  `livebench` describes LiveBench 2.0; `vellum-llm-leaderboard` points at llmleaderboard.com, where
  vellum.ai now redirects; `vals-index` gains its access value.
- **Removed** opinion about which board suits what, and coverage figures no source states.

### Content (benchmark accuracy pass)

- **Changed** the 43 benchmark records written before November 2026, each checked against the
  benchmark's own paper or maker page. Names, authors, years, dataset sizes, splits, formats and
  metrics now match those sources, and `sources` lists the pages used.
- **Removed** the `saturation` field from those records, together with prose about saturation,
  difficulty and model scores that no source stated. A paper-stated figure that remains, such as a
  human baseline, is attributed to the paper and dated.
- **Changed** `gpqa` moves from "Frontier / Hardest" to "Knowledge & Academic Reasoning", the
  category of `gpqa-diamond`, because both describe graduate-level science questions.
- **Changed** in 27 records, the `examples` field or the `Example` body section now quotes an item
  from the benchmark's paper or dataset, or describes the task format. The `worked_examples` panels
  are unchanged.

### Content (Professional Work category)

- **Added** the benchmark category "Professional Work" to the `category` enum of
  `benchmark.schema.json`. It is a content-only change: no field changed, so the schema stays at 3.0
  and existing records stay valid.
- **Changed** `gdpval`, `remote-labor-index` and `harvey-lab` move from "Agent & Tool Use" to
  "Professional Work": each is built from real professional work products judged for acceptance.
- **Changed** `healthbench` moves from "Truthfulness & Safety" to "Knowledge & Academic Reasoning":
  it scores answers to health conversations against physician-written rubrics, not hallucination or
  abstention behaviour.

### Schema 3.0 (evaluation metrics reshaped; standards added)

- **Changed (breaking, for `evaluation-metric` only)** the `evaluation-metric` type, which had no
  records. Added required `measures` (one sentence: what a high score means), `needs[]` (what must
  be supplied to compute it), `judged_by` (`code`, `model` or `human`: what decides the score in
  the defining source) and `defined_in` (`{title, url}` of the defining paper or documentation);
  added optional `implemented_by[]` (`framework/<slug>` IDs from the frameworks repo). Removed
  `needs_reference_answer` and `needs_judge_model`, which `needs` and `judged_by` replace. `range`
  became optional: it is written only when the defining source states one. Body sections are now
  What It Measures, How It Is Computed, Limits.
- **Added** 13 `evaluation-metric` records: context precision, context recall, faithfulness and
  answer relevancy (as defined by Ragas), mean reciprocal rank, normalized discounted cumulative
  gain, exact match, ROUGE, BERTScore, attack success rate (HarmBench), StrongREJECT score, task
  success rate (WebArena) and AST accuracy (Berkeley Function-Calling Leaderboard).
- **Added** the `standard` type (`standards/`, `standard/<slug>`): a standard, framework,
  regulation or guidance document that governs AI systems. `issuer`, `kind` (standard, framework,
  regulation, guidance), `url` and `applies_to` are required; optional `version`, `published` and
  `status`, each as the issuer states it. Body sections: What It Is, Structure, Why It Matters For
  LLM Applications. 5 records: OWASP Top 10 for LLM Applications (2025), NIST AI Risk Management
  Framework with its Generative AI Profile, the EU AI Act and MITRE ATLAS.
- **Added** `standard` to the shared `type` enum, `meta.json` and `registry.json`, with a template.
- **Removed** the `evaluation-framework` type (its schema, template, and `registry.json`, `meta.json`
  and shared `type` enum entries). It had no records: an evaluation tool is one `framework` record
  in the frameworks repo (category `evaluation` or `guardrails`), which the Evals Tools page lists.

### Schema 2.2 (benchmark categories; additive)

- **Added** three values to the `category` enum of the `benchmark` type: `Cybersecurity`,
  `Voice & Speech` and `Science & Research`. Adding values loosens the rule, so no other record
  changes schema version. `cybergym`, `cwe-bench`, `sec-bench` and `webexploitbench` moved to
  `Cybersecurity`, `vamos-bench` to `Voice & Speech`, and `terminal-bench-science` to
  `Science & Research`.

### Schema 2.1 (leaderboards, evaluation frameworks and metrics; additive)

- **Added** the `leaderboard` type (`leaderboards/`, `leaderboard/<slug>`): an outside leaderboard
  as a thing. `name`, `maintainer`, `url`, `update_cadence` are required; optional `tagline`,
  `ranks`, `benchmarks[]` (`benchmark/<slug>`), `coverage`, `data_licence`, `free_access` and
  `score_origin` (self-reported, independent, mixed). Body sections: What It Ranks, How To Read
  It, Caveats. 6 records, copied word for word from the `LEADERBOARDS` constant of the Evals page.
- **Added** the `evaluation-framework` type (`frameworks/`, `evaluation-framework/<slug>`): a tool
  that evaluates LLM applications or agents. `name`, `maintainer`, `repository_url`, `license`,
  `scope` (application, agent, model) and `languages[]` are required; optional `docs_url` and
  `metrics[]` (`evaluation-metric/<slug>`). Body sections: What It Is, When To Use, How It Works,
  Limitations, References. No records yet.
- **Added** the `evaluation-metric` type (`metrics/`, `evaluation-metric/<slug>`): `name`,
  `category` (retrieval, generation, agent, classification, ranking, safety), `range` (`{min,
  max}`, null for an open bound), `direction`, `needs_reference_answer` and `needs_judge_model`
  are required; optional `related_metrics[]`. Body sections: What It Measures, How It Is Computed,
  When To Use, Failure Modes, References. No records yet.
- **Added** the three types to the shared `type` enum, their templates, and `meta.json` /
  `registry.json` entries; all three schemas reject unknown fields.

### Schema 2.0 (score sheets; breaking)

- **Added** the `score-sheet` type (`scores/`, `score-sheet/<model-slug>`): `model` (a
  `model/<slug>` ID) and `scores`, a list of `{ benchmark, value, scale, source, observed_on }`
  with optional `self_reported`, `method` and `note`. `scale` is `percent` or `fraction`; values
  are never rescaled. Optional body section: Notes.
- **Removed** the `leaderboard-entry` type (its `leaderboards/` folder, schema and template). It
  folds into `score-sheet`: the five score fields (`mmlu`, `humaneval`, `gsm8k`, `truthfulqa`,
  `arc_challenge`) became `scores` entries with `scale: percent`, each `*_caveat` became the
  score's `note`, `self_reported` moved onto each score, and the Notes section carried over.
  `model_name`, `organization`, `params_b` and `license` are dropped: they are facts of the
  `model` record.
- **Migrated** the 10 leaderboard entries and the benchmark scores held inside 7 model records
  (`scale: fraction`) into 10 `score-sheet` records (59 scores). Two scores of
  `model/deepseek-v3` (`HumanEval-Mul`, `MATH-500`) match no `benchmark` record and were skipped;
  15 leaderboard values equal to a model-record value were merged into it.
- **Changed** the shared base `type` list: `leaderboard-entry` out, `score-sheet` in.

### Added
- Repository scaffold to the content-repo standard: `meta.json`, `schema/registry.json`, the four
  JSON Schemas (`_shared`, `benchmark`, `evaluation-dataset`, `leaderboard-entry`), templates, and
  docs (`README`, `AGENTS`, `CONVENTIONS`).
- Initial evaluation content library (schema version 1.0), all cited:
  - **16 benchmark cards** — MMLU, MMLU-Pro, GPQA, ARC-Challenge, HellaSwag, WinoGrande, BBH,
    TruthfulQA, IFEval, GSM8K, MATH, AIME, DROP, HumanEval, MBPP, SWE-bench — each with what it
    tests, its metric, prompt format, known limitations/contamination, and a worked example.
  - **9 evaluation datasets & harnesses** — lm-evaluation-harness, HELM, OpenAI Evals, BIG-bench,
    AGIEval, Chatbot Arena (LMArena), MT-Bench, AlpacaEval, LiveBench.
  - **10 leaderboard rows** — vendor-reported MMLU / HumanEval / GSM8K / TruthfulQA / ARC-Challenge
    for ten notable models, each marked `self_reported` and cited to its technical report.

## Schema versions

- **1.0** — initial schema for the three evaluation content types.
- **2.0** — `leaderboard-entry` replaced by `score-sheet` (breaking).
- **2.1** — `leaderboard`, `evaluation-framework` and `evaluation-metric` types.
- **2.2** — three new benchmark categories (additive).
- **3.0** — `evaluation-metric` reshaped (breaking for that type, which had no records); `standard` type.
- **3.1** — optional `openness` and `openness_note` on `benchmark` (additive).
