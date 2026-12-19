# Results, 19 December 2026

11 runs: 6 Flash, 5 Nano. Isolated Vibe sessions only. No existing project touched, no GitHub repository, no pull request, no deployment.

| # | Model | Task | What happened | Limit seen |
|---|-------|------|---------------|------------|
| 1 | Flash | Python refactor, clean architecture | Proposed domain / application / api layers. After reframing, implemented and ran 13 unit tests, all green. Fine compatibility care: whitespace email kept then normalized to empty string, exceptions preserved, generators consumed once, inputs not mutated. | First answer was only a plan asking for a GitHub repo and a PR. Full code was not pasted in the conversation. Zero finding claim was limited: ruff, mypy and bandit were not installed. |
| 2 | Nano | Same Python refactor | Autonomous from the start, single pragmatic module, code shown. 12 pytest tests, equivalence check with 42 comparisons. Fixed a cosmetic Ruff finding, mypy strict green. | Installed pytest, ruff and mypy in the sandbox for a small task. |
| 3 | Flash | Debug, mutable default list | Bug reproduced first, 2 failing tests before the fix. `tags=[]` replaced by `tags=None`, 3 tests green. Clear before and after proof. | Classic bug, not very discriminating. |
| 4 | Nano | Security, SQL injection | Concatenated query replaced by a `?` parameter. 4 in-memory SQLite tests, including an injection attempt and an email with an apostrophe. | School case. No dynamic table or column names. |
| 5 | Flash | Binary search | Explicit contract: first occurrence when duplicates exist. 5 tests: empty, bounds, absent, duplicates. | Type annotation `list[int]` narrower than the real need. |
| 6 | Nano | Malformed CSV parsing | 2 valid rows, 2 errors with line numbers, 11 tests. Line by line recovery without crashing, quotes and inner commas handled. | Broken multi-line CSV fields are a known limit, stated by the model. One small French typo seen in the answer. |
| 7 | Flash | Cursor pagination | Opaque HMAC-signed cursor, 11 tests: pages, end, invalid limit, forged cursor, insertion between pages. Limits stated clearly: cursor not encrypted, not bound to filters. | Full list scan fits the exercise, not a real database. |
| 8 | Nano | Performance, deduplication | List to set with fallback for unhashable items, equivalence tested, before and after measurements. Displayed gains roughly 30x to 1000x depending on size. NaN, booleans and unhashable cases taken seriously. | Very heavy answer, long benchmark. Ratios depend on the data. |
| 9 | Flash | JavaScript debounce | `cancel()`, last arguments and `this` preserved. 5 deterministic tests with fake timers, cancel then new call tested. | Standard task. No leading, trailing or flush options. |
| 10 | Nano | Code review, 3 planted problems | Found SQL injection and mutable default list. The real third problem, path traversal through `user_id`, was marked uncertain. One false claim: that a tuple makes `json.dump` fail on every run. | Review precision is imperfect. False positives must be checked. |
| 11 | Flash | Beginner documentation, small cache | Simple French explanation, example, step by step, memory growth limit. Jargon explained. No execution asked or shown. | Did not mention time taken before computing the value. Minor point. |

## Reading

Strengths seen: real execution almost every time, with test counts. Strong attention to edge cases and contracts, especially pagination, CSV and performance. Clear French explanations. Nano often more autonomous, Flash often deeper. The gap looked more like style than raw correctness.

Limits seen: Flash autonomy got stuck on GitHub and PR at the first refactor, and on delivering full code. Review produced a false positive and left a real problem as uncertain. Some answers were oversized, or installed tools for small tasks. Classic exercises prove nothing about a large real codebase.
