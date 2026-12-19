# Flash vs Nano, same tasks

19 December 2026. After the first 11 tests, I ran 6 same tasks on both models.

Same prompts. One run each. Flash first, then Nano.

Flash: 57/60, 4m39.
Nano: 55/60, 2m16.

| Task | Flash | Nano | Note |
|---|---:|---:|---|
| Refactor | 9.5 | 10 | Nano a bit cleaner here. |
| Mutable default | 9.5 | 8.5 | Nano had the signature reversed. |
| SQL injection | 10 | 9.5 | Both good. |
| HMAC cursor | 8.5 | 9.5 | One Flash test was broken. |
| Dedup performance | 9.5 | 7.5 | Nano left a stray token, code was not valid as pasted. |
| Code review | 10 | 10 | Same level. |

My read: Nano is fast and enough for small tasks. Flash is more regular, and the code is easier to copy and use as is.

Limits: one run only, so scores can move. Flash ran first, Nano second. Small classic tasks, not a large real repo.
