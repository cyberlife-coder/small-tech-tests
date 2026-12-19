# Results, 19 December 2026

11 runs, 6 Flash and 5 Nano. Isolated sessions. No project touched, no repo, no PR.

| # | Model | Task | What happened | Limit |
|---|-------|------|---------------|-------|
| 1 | Flash | Python refactor | Domain / application / api layers. After reframing, 13 unit tests green. Good care on compatibility: email whitespace, exceptions, generators used once, inputs not changed. | First answer was just a plan, asking for a GitHub repo and PR. Full code not pasted. Ruff, mypy, bandit not installed, so zero finding was limited. |
| 2 | Nano | Same refactor | Autonomous, one simple module, code shown. 12 pytest tests, 42 equivalence comparisons. Mypy strict green. | Installed pytest, ruff and mypy for a small task. |
| 3 | Flash | Debug, mutable default | Bug shown first, 2 tests failing. `tags=[]` became `tags=None`, 3 tests green. | Classic bug, easy. |
| 4 | Nano | SQL injection | Query with `?` parameter. 4 SQLite tests in memory, injection try and email with apostrophe included. | School case, no dynamic table names. |
| 5 | Flash | Binary search | First occurrence if duplicates. 5 tests: empty, bounds, absent, duplicates. | `list[int]` a bit narrow. |
| 6 | Nano | Bad CSV | 2 good rows, 2 errors with line numbers, 11 tests. Quotes and commas inside handled, no crash. | Broken multi-line fields still a limit, said by the model. Small French typo in answer. |
| 7 | Flash | Cursor pagination | Opaque HMAC cursor, 11 tests: pages, end, bad limit, forged cursor, insert between pages. Limits said clearly. | Full list scan, fine for exercise, not a real database. |
| 8 | Nano | Performance, dedup | Set with fallback for unhashable items, equivalence tested, before / after measures. Gains shown roughly 30x to 1000x. NaN and booleans taken seriously. | Answer very long. Ratios depend on data. |
| 9 | Flash | JS debounce | `cancel()`, last arguments and `this` kept. 5 tests with fake timers. | Standard task, no leading / trailing / flush. |
| 10 | Nano | Code review | Found SQL injection and mutable default. Path traversal via `user_id` marked uncertain, but it was real. False claim on tuple and `json.dump`. | Review not precise enough. Check false positives. |
| 11 | Flash | Documentation, cache | Simple French, example, step by step, memory limit. No execution asked. | Time before computing the value not mentioned. Small point. |

## My read

Tests really ran almost every time. Good on edge cases, mostly pagination, CSV, performance. French explanations clear.

Nano more autonomous. Flash deeper. Difference looked more like style than correctness.

Limits: Flash blocked on repo / PR first time. Review false positive. Some answers too big, or tools installed for small tasks.

Classic exercises. Nothing proven for a large codebase.
