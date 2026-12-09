---
id: benchmark/graphwalks
type: benchmark
slug: graphwalks
schema_version: 4.0
title: GraphWalks
name: GraphWalks
category: Long Context
description: 'An OpenAI long-context benchmark: the prompt lists a huge directed graph as edges and the model must run a breadth-first search or find parents.'
what_is_it: GraphWalks is an OpenAI dataset, first published in April 2025 and introduced with GPT-4.1, for multi-hop reasoning over long contexts. The prompt fills the context with a directed graph written as edges between hash-named nodes, then asks for either a breadth-first search (BFS) from a node to a given depth or the parents of a node. The answer is a set of nodes. The Hugging Face dataset openai/graphwalks has 1,150 problems of two types, bfs and parents, with prompts from about 2.6 thousand to 1.75 million characters.
why_people_use_it: 'OpenAI designed it so the task cannot be solved by reading the prompt once from start to end: the model has to combine edges scattered across the whole input. Answers are checked by a program, so grading is cheap. OpenAI reports four numbers: BFS and parents, each below and above 128k tokens.'
method: 'Single turn: the whole prompt is sent as one user message. It opens with the BFS and parents rules and three worked examples (3-shot), then the graph and the operation. The model must end with a line ''Final Answer: [node, node, ...]'', which a script parses and compares as a set with the expected nodes.'
metric: F1 over the returned node set, between 0 and 1 and usually shown as a percentage. Recall = correct nodes returned / expected nodes; precision = correct nodes returned / nodes returned; F1 is their harmonic mean. A parse failure scores 0, and an empty answer to an empty key scores 1.
format: Single-turn, text-only, 3-shot. Prompts range from about 2.6 thousand to 1.75 million characters; expected answers hold from 0 to about 6,900 nodes.
limitations: All prompts and solutions are public, so contamination is possible. The graphs are synthetic, so a high score does not show real-world long-context skills such as codebase work. A 27 February 2026 bug fix corrected 24 of 400 parents samples in the 128k-and-shorter file that wrongly included the root node, and clarified the BFS wording, without a new version name; rows carry the dates 2025-04-12 or 2026-02-27, so older scores may refer to the earlier files. Long BFS answers can exceed a model's output limit. Vendor tables use their own length slices, so check which slice a score covers.
citation: https://huggingface.co/datasets/openai/graphwalks
openness: open
openness_note: All 1,150 prompts and expected node sets are public on Hugging Face under the MIT licence, and the dataset card spells out the answer-parsing and F1 grading rules.
worked_examples:
- task_type: Breadth-first search at depth 2
  input: 'Graph edges (hash-named nodes): `a1b2 -> c3d4`, `a1b2 -> e5f6`, `c3d4 -> g7h8`, `e5f6 -> g7h8`, `e5f6 -> i9j0`, `g7h8 -> k1l2`. Operation: ''Perform a BFS from node a1b2 with depth 2.'' The real prompt buries thousands of such edges inside a very long context.'
  success:
    answer: 'Final Answer: [g7h8, i9j0]'
    why: Depth 1 from a1b2 is c3d4 and e5f6; depth 2 adds g7h8 and i9j0, which are the nodes at exactly that depth. Recall and precision are both 1, so F1 is 1.
  failure:
    answer: 'Final Answer: [c3d4, e5f6, g7h8, i9j0]'
    why: It returns every node reached up to depth 2 instead of only those at depth 2. Recall is 1 but precision is 0.5, so F1 is about 0.67 rather than 1.
  checks: Whether the model tracks the level of each node across edges scattered in a long input, and returns only the requested frontier.
  scoring: 'F1 over the returned node set against the expected set (recall and precision combined), per problem; a missing or malformed Final Answer line scores 0.'
- task_type: Parents of a node
  input: 'Graph edges: `m1n2 -> q7r8`, `o3p4 -> q7r8`, `q7r8 -> s9t0`, `u1v2 -> o3p4`. Operation: ''Find the parents of node q7r8.'' The real prompt hides the relevant edges among a vast number of unrelated ones.'
  success:
    answer: 'Final Answer: [m1n2, o3p4]'
    why: Parents are the nodes with a direct edge into q7r8, which are m1n2 and o3p4; the set matches the expected one, so F1 is 1.
  failure:
    answer: 'Final Answer: [m1n2, o3p4, u1v2]'
    why: It follows the chain one hop too far and adds u1v2, a grandparent. Precision falls to 2/3 while recall stays 1, so F1 is 0.8.
  checks: Whether the model resolves direct edges into a node without drifting into multi-hop ancestors.
  scoring: 'F1 over the returned node set against the expected set, per problem; a missing or malformed Final Answer line scores 0.'
- task_type: Answer format failure
  input: 'The same graph and BFS question as above, but the prompt reminds the model that the response must end with a line ''Final Answer: [node, node, ...]''.'
  success:
    answer: 'Walks the graph in its reasoning, then ends the reply with a single line ''Final Answer: [g7h8, i9j0]''.'
    why: The grading script reads only the last line, finds the bracketed list and compares it with the key, so a correct set is credited.
  failure:
    answer: Reasons correctly to g7h8 and i9j0 but ends with the sentence 'So the nodes at depth 2 are g7h8 and i9j0.'
    why: The parser finds no 'Final Answer:' list on the last line, so the problem scores 0 even though the reasoning was right.
  checks: Whether the model follows the output contract the grader depends on, not only the graph reasoning.
  scoring: 'F1 over the returned node set against the expected set; a parse failure scores 0.'
tags:
- long-context
- graph
- reasoning
- synthetic
- openai
updated: '2026-12-09'
sources:
- url: https://huggingface.co/datasets/openai/graphwalks
  title: openai/graphwalks — Hugging Face dataset card (MIT)
  trust: 0.9
- url: https://openai.com/index/gpt-4-1/
  title: Introducing GPT-4.1 in the API (OpenAI, Graphwalks section)
  trust: 0.95
---

## What It Tests

Whether a model can **follow relationships across a very long input** and compute over them.

- **BFS** — return the nodes at exactly a given depth from a start node, not the start node itself.
- **Parents** — return all nodes with an edge into a given node.
- **Scale** — prompts from a few thousand characters up to about 1.75 million.

**Who built it:** OpenAI; the dataset card dates the first publication 12 April 2025, and OpenAI introduced it in its GPT-4.1 announcement. A **breadth-first search** explores a graph level by level: first the direct neighbours, then their neighbours, and so on.

## How It Scores

**F1** between the returned node set and the key, computed per problem.

- **Recall** — correct nodes returned / expected nodes.
- **Precision** — correct nodes returned / nodes returned.
- **F1** — the harmonic mean of the two, so both missing and extra nodes cost points.
- **Parsing** — only the last line counts; without "Final Answer:" and a bracketed list, the problem scores 0.
- **Reading it** — F1 is not the share of problems solved.

## Format

One user message, answer as a bracketed node list on the last line.

- **Size** — 1,150 rows in one split, Parquet files.
- **Fields** — `prompt`, `answer_nodes`, `prompt_chars`, `problem_type` (`bfs` or `parents`) and `date_added`.
- **Slices** — OpenAI reports below and above 128k tokens separately.

## Limitations

- **Public data.** Prompts and solutions are public.
- **Synthetic.** Hash-named graphs may not reflect real tasks such as large codebases.
- **Silent fix.** The 2026 bug fix changed 24 labels and the BFS wording without a new version name.
- **Output limits.** Long BFS answers can be longer than a model may emit.

## Example

From the prompt shape on the dataset card (MIT licence), a tiny graph:

- **Edges** — `uvwx -> alke`, `abcd -> uvwx`, `abcd -> efgh`, `efgh -> uvwx`.
- **Operation** — "Perform a BFS from node abcd with depth 1."
- **Final Answer** — **[uvwx, efgh]**.

Under the card's parents rule, the same edges make the parents of `uvwx` **[abcd, efgh]**. Real prompts use thousands of hash-named nodes instead of these four.

## How To Run It

The maker publishes the data and the scoring rules on its dataset card, with no single runner.

- **Run guide** — [openai/graphwalks dataset card, "Extraction and Grading"](https://huggingface.co/datasets/openai/graphwalks): the parsing function and the recall, precision and F1 rules.
- **Task data** — [openai/graphwalks on Hugging Face](https://huggingface.co/datasets/openai/graphwalks): all 1,150 prompts and expected node sets (MIT).
- **Common runner** — [lm-evaluation-harness task](https://github.com/EleutherAI/lm-evaluation-harness/tree/main/lm_eval/tasks/graphwalks): third-party harness most labs use; tasks `graphwalks_128k` and `graphwalks_1M`.
