# Tasks

Rebuilt in English, not exact transcripts. Sessions were in French, isolated, no repo, no PR, no deployment.

1. Refactor, Flash and Nano: small Python module `process(users, min_age=18)`. Clean architecture, implement, unit tests, review until zero finding, same visible behaviour.
2. Debug, Flash: mutable default argument bug. Failing tests first, then fix, then green tests.
3. Security, Nano: SQL query built by concatenation. Fix it, test in memory with SQLite, include an injection try.
4. Binary search, Flash: clear contract for duplicates. Test empty, bounds, absent, duplicates.
5. CSV, Nano: parse bad CSV without crashing. Keep good rows, errors with line numbers.
6. Pagination, Flash: cursor pagination, opaque signed cursor. Test pages, end, bad limits, forged cursor, insert between pages.
7. Performance, Nano: faster deduplication, same result, unhashable items too. Measure before and after.
8. Debounce, Flash: JavaScript debounce with cancel, last arguments and `this` kept. Fake timers.
9. Code review, Nano: small module, 3 planted problems, findings by severity.
10. Documentation, Flash: explain a small Python cache in simple French, example, step by step, one important limit.
