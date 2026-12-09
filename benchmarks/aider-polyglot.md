---
id: benchmark/aider-polyglot
type: benchmark
slug: aider-polyglot
schema_version: 4.0
title: Aider Polyglot
name: Aider polyglot
category: Code Generation
description: 225 hard Exercism coding exercises in C++, Go, Java, JavaScript, Python and Rust, solved through the Aider coding assistant and checked by unit tests.
what_is_it: 'Aider''s polyglot benchmark tests how well a model follows instructions and edits code without human help, inside the Aider coding assistant. It uses the 225 hardest of the 697 Exercism exercises in six languages: C++ (26), Go (39), Java (47), JavaScript (49), Python (34) and Rust (30). An exercise was kept if 3 or fewer of the seven models Aider tried at launch solved it. Aider launched it on 2024-12-21, maintains it, and publishes results on its LLM leaderboards page; the exercises are in the public Aider-AI/polyglot-benchmark repository.'
why_people_use_it: Aider built it because its original 133-problem Python benchmark was saturating, with top scores above 80%. It measures both writing correct code and producing edits in a format the tool can apply, across several languages.
method: Aider sends the model the exercise's Exercism instructions and the stub solution file(s); the unit tests are not shown. The tests are then run. If they fail, the test output is sent back and the model gets a second try. The harness runs inside a Docker container. Each run records the model, the edit format and the Aider commit, which Aider says are enough to reproduce it.
metric: 'Percent correct: the share of the 225 exercises whose unit tests all pass by the second try (pass_rate_2; higher is better). The leaderboard also lists the share of cases with a correct edit format and the run''s cost; each entry''s details give the first-try pass rate.'
format: 'Agentic code editing through Aider: instructions plus stub files, hidden unit tests, up to two tries with test feedback; the edit format (for example whole, diff or architect) is part of each result.'
limitations: 'Results measure the model together with Aider''s prompts and the chosen edit format: Aider tests the ability to format code edits as well as write code, so a correct solution in an edit Aider cannot apply does not count. A result is tied to its model, edit format and Aider commit, and the same model can appear with several edit formats.'
citation: https://aider.chat/2024/12/21/polyglot.html
openness: open
openness_note: The 225 exercises with their instructions, stubs and unit tests are public in the Aider-AI/polyglot-benchmark repository (used under Exercism's open-source licences), and the harness that scores them is public in the Aider repository.
worked_examples:
- task_type: Python multi-file / algorithmic edit (diff edit format)
  input: 'Exercism instructions and stub `book_store.py` asking for `total(basket)` choosing the grouping of five books that yields the maximum multi-title discount (up to 25%). Hidden pytest suite runs after each edit.'
  success:
    answer: Emit a valid search/replace diff implementing dynamic programming or memoized search over title counts, pass all unit tests on try 1 or after reading the try-1 test failure output on try 2.
    why: Aider applies the diff cleanly and every hidden unit test passes by the second try, counting toward `pass_rate_2`.
  failure:
    answer: Write a greedy grouping algorithm that takes the largest set first, failing `[1, 1, 2, 2, 3, 3, 4, 5]` (where two groups of four beat five plus three), then emit a malformed diff block on the second try that Aider cannot apply.
    why: Fails both algorithmically on try 1 and on edit formatting on try 2; Aider only credits exercises whose unit tests all pass by try 2.
  checks: Whether a model combines algorithmic correctness with strict adherence to the harness's edit format across up to two attempts.
  scoring: 'Percent correct (`pass_rate_2`): share of the 225 exercises whose hidden unit tests all pass by the second try.'
- task_type: Rust ownership and trait exercise
  input: 'Exercism instructions and Rust stub `src/lib.rs` with Cargo tests hidden from the model; model must return edits in Aider''s configured format.'
  success:
    answer: Implement the trait bounds and lifetime signature cleanly in the edit format; if the compiler rejects a borrow on try 1, read the returned `cargo test` error and fix the lifetime on try 2 so all tests pass.
    why: Using the second-try compiler and test feedback to repair a real borrow-checker error passes all unit tests within the two-try budget.
  failure:
    answer: Fix the borrow error on try 2 by altering the public function signature to take owned values instead of references, making the hidden test harness fail to compile.
    why: Changing a stub's public API breaks the hidden unit tests' call sites, so the exercise fails at the second try.
  checks: Whether a model repairs compiler/test failures on its second attempt without breaking the stub's public interface.
  scoring: 'Percent correct (`pass_rate_2`): share of the 225 exercises whose hidden unit tests all pass by the second try.'
- task_type: Go concurrency / error-handling exercise
  input: 'Exercism instructions and Go stub file requiring thread-safe state updates and sentinel error returns, tested by hidden `go test` cases.'
  success:
    answer: Protect shared map accesses with a `sync.Mutex`, return the expected error values, and verify edge cases in the formatted edit so `go test` passes all cases.
    why: Both thread safety and exact sentinel errors satisfy the hidden unit test suite within two tries.
  failure:
    answer: Implement the logic without synchronization; single-threaded tests pass in spirit, but the hidden concurrent test triggers a race or wrong count, and the retry only adds a channel without closing it, causing a deadlock timeout.
    why: Concurrent edge-case and resource-cleanup failures prevent all hidden unit tests from passing by try 2.
  checks: Whether a model writes concurrent, test-clean code across languages rather than only single-path logic.
  scoring: 'Percent correct (`pass_rate_2`): share of the 225 exercises whose hidden unit tests all pass by the second try.'
examples:
- 'Python exercise book-store: price a basket of books from a five-book series where one copy costs $8 and sets of different titles earn discounts from 5% to 25%, choosing the grouping with the largest discount.'
tags:
- code
- code-editing
- multi-language
- exercism
- aider
updated: '2026-12-09'
sources:
- url: https://aider.chat/docs/leaderboards/
  title: Aider LLM Leaderboards
  trust: 0.95
- url: https://aider.chat/2024/12/21/polyglot.html
  title: o1 tops aider's new polyglot leaderboard (Aider, 2024-12-21)
  trust: 0.95
- url: https://github.com/Aider-AI/aider/blob/main/benchmark/README.md
  title: Aider benchmark harness README (Aider-AI/aider)
  trust: 0.95
- url: https://github.com/Aider-AI/aider/blob/main/benchmark/benchmark.py
  title: Aider benchmark harness source, benchmark.py (Aider-AI/aider)
  trust: 0.95
- url: https://github.com/Aider-AI/polyglot-benchmark
  title: Aider polyglot benchmark exercises (Aider-AI/polyglot-benchmark)
  trust: 0.95
- url: https://github.com/Aider-AI/aider/blob/main/aider/website/_data/polyglot_leaderboard.yml
  title: Aider polyglot leaderboard data file (Aider-AI/aider)
  trust: 0.95
- url: https://aider.chat/docs/benchmarks.html
  title: GPT code editing benchmarks (Aider, original benchmark method)
  trust: 0.85
- url: https://raw.githubusercontent.com/Aider-AI/polyglot-benchmark/main/python/exercises/practice/book-store/.docs/instructions.md
  title: book-store exercise instructions (Aider-AI/polyglot-benchmark)
  trust: 0.9
related:
- benchmark/swe-bench
---

## What It Tests

Whether a model can **write and edit code that passes unit tests** in six languages, driven through the Aider coding assistant.

- **Exercises** — 225 Exercism problems in C++, Go, Java, JavaScript, Python and Rust.
- **Hard by selection** — kept only if 3 or fewer of seven launch models solved them.
- **Editing** — the model must return changes in a format Aider can apply.
- **Per language** — C++ 26, Go 39, Java 47, JavaScript 49, Python 34, Rust 30.
- **Data** — exercises in the public `Aider-AI/polyglot-benchmark` repository, used under Exercism's open-source licences.

## How It Scores

**Percent correct** = exercises whose unit tests all pass by the second try / 225.

- **Two tries** — after a failure the model sees the test output and tries once more.
- **Headline** — pass rate after the second try (pass_rate_2).
- **Also shown** — correct edit format rate, cost, and the first-try pass rate in each entry's details.

## Format

Aider sends the instructions and stub files; tests stay hidden from the model. The harness runs in Docker, and each result names its edit format.

## Limitations

- **System, not model alone.** Aider's prompts and edit format are part of the score.
- **Format counts.** An edit Aider cannot apply fails even if the code idea is right.
- **Setup-dependent.** One model may have several entries, one per edit format.

## Example

From the public repository, the Python exercise **book-store**. Its instructions say: "One copy of any of the five books costs $8. If, however, you buy two different books, you get a 5% discount on those two books." Larger sets of different titles earn bigger discounts, up to 25%.

- **Task** — fill in the stub so it returns the lowest price for any basket, choosing the best grouping.
- **Scoring** — Aider applies the model's edit and runs the hidden unit tests; on a failure the model sees the test output and tries once more.
- **Counts** — only if all tests pass by that second try.

## How To Run It

Aider Polyglot runs inside Docker on **Aider's benchmark harness** (`./benchmark/benchmark.py` in `Aider-AI/aider`).

- **Run guide** — [Aider benchmark harness README](https://github.com/Aider-AI/aider/blob/main/benchmark/README.md): Docker setup, cloning exercises and running `benchmark.py` with `--model` and `--edit-format`.
- **Task data** — [Aider-AI/polyglot-benchmark on GitHub](https://github.com/Aider-AI/polyglot-benchmark): the 225 Exercism exercises, stubs and hidden unit tests across six languages.
- **Leaderboard** — [Aider LLM Leaderboards](https://aider.chat/docs/leaderboards/): `pass_rate_2`, edit-format accuracy and run costs.
- **Paper** — [o1 tops aider's new polyglot leaderboard](https://aider.chat/2024/12/21/polyglot.html): selection of the 225 hard exercises and benchmark protocol.
