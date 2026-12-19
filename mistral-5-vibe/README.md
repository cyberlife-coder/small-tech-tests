# Mistral 5 Flash and Nano in Vibe: 11 small tests

Small, honest tests of Mistral 5 Flash and Mistral 5 Nano in Mistral Vibe, run on 19 December 2026.

This is not a benchmark. These are 11 small coding tasks in isolated Vibe sessions, with real test execution when the task asked for it. The goal was simple: see how the models behave in a real agentic coding flow, what they understand, where they get stuck, and if the review finds real problems.

## Summary

- 11 runs in total: 6 with Flash, 5 with Nano.
- Tasks: refactor, debug, security, parsing, pagination, performance, JavaScript debounce, code review, documentation.
- Tests really ran in most sessions, with counts shown in the interface.
- Flash often reasoned more deeply on edge cases and contracts.
- Nano was often more autonomous and simpler to review.
- Review needs a critical eye: one false positive, and one real problem marked as uncertain.
- Classic exercises only. This says nothing final about a large real repository.

## Files

- [results.md](results.md): the 11 tests, one by one.
- [methodology.md](methodology.md): how the tests were run, and their limits.
- [prompts.md](prompts.md): task descriptions, reconstructed faithfully, not exact prompt transcripts.
- [volatility.md](volatility.md): plan to rerun the same tasks several times and measure variance.
- [screenshots/](screenshots/): a few Vibe session screenshots from the test morning.

## Context

Mistral 5 Nano and Flash were announced in preview on 17 December 2026, open weight, available to paying users in Mistral Vibe: https://mistral.ai/news/mistral-5/

Original discussion, in French, on r/MistralAI: https://www.reddit.com/r/MistralAI/comments/1yol1yp/11_petits_tests_de_mistral_5_flash_et_nano_dans/

## License

MIT, see [LICENSE](../LICENSE).
