# Tasks

Faithful reconstructions of the 10 task types, in English. These are not exact prompt transcripts. The original sessions were in French, in isolated Vibe sessions, with no GitHub repository, no pull request and no deployment.

1. Refactor, Flash and Nano: explore a small draft Python module `process(users, min_age=18)`, propose a clean architecture refactor, implement it, write unit tests, review security and quality until zero finding, without changing visible behaviour.
2. Debug, Flash: find and fix a mutable default argument bug, prove it with failing tests first, then show green tests.
3. Security, Nano: fix a SQL query built by string concatenation, prove it with in-memory SQLite tests, including an injection attempt.
4. Binary search, Flash: implement binary search with an explicit contract for duplicates, test empty, bounds, absent and duplicate cases.
5. CSV parsing, Nano: parse malformed CSV without crashing, keep valid rows, report errors with line numbers.
6. Cursor pagination, Flash: implement cursor pagination with an opaque signed cursor, test pages, end, invalid limits, forged cursors and insertion between pages.
7. Performance, Nano: speed up deduplication, keep exact equivalence including unhashable items, measure before and after.
8. Debounce, Flash: implement JavaScript debounce with cancel, last arguments and `this` preserved, deterministic tests with fake timers.
9. Code review, Nano: review a small module with 3 planted problems, report findings by severity.
10. Documentation, Flash: explain a small Python cache module in simple French for a beginner, with an example, step by step behaviour and one important limit, without rewriting all the code.
