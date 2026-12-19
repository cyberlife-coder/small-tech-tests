# Volatility plan

One run per task says little about variance. A comment on r/MistralAI rightly asked for reruns. Here is the plan, not yet executed.

## Rerun protocol

- Same 10 task types, same wording, fresh isolated session each time.
- 5 reruns per task and model. That is 10 tasks x 2 models x 5 runs = 100 runs. Start smaller if time is short: 3 reruns on 4 key tasks, refactor, pagination, CSV, code review.
- Record for each run: model, date and time, task, tests run and passed, edge cases handled, false positives, autonomy blocks, answer length, time to first useful code, time to green tests.
- Score simply: pass, partial, fail. No invented precision.
- Keep screenshots for failures and surprising successes only.
- Publish raw counts, not only averages. Variance is the point.

## What to watch

- Does Flash still ask for a GitHub repo and PR on the first refactor, or was that a one-off?
- Does Nano review still produce a false positive, and does it catch path traversal cleanly?
- Are test counts stable, or does coverage quality move a lot between runs?
- Does Nano keep installing tools for small tasks?
- Do performance ratios stay in the same order of magnitude?

## Results table template

| Task | Model | Runs | Pass | Partial | Fail | False positives | Notes |
|------|-------|------|------|---------|------|-----------------|-------|
| Refactor | Flash | 0 | | | | | |
| Refactor | Nano | 0 | | | | | |
| Pagination | Flash | 0 | | | | | |
| CSV | Nano | 0 | | | | | |
| Code review | Nano | 0 | | | | | |
