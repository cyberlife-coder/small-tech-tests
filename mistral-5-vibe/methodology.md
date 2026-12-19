# Methodology

Date: 19 December 2026, morning, Europe/Paris.

Models: Mistral 5 Flash Preview and Mistral 5 Nano Preview, selectable in Mistral Vibe Code. Flash was used with high effort, the default shown in the interface.

Setup:

- Isolated Vibe sessions only.
- No existing project touched.
- No GitHub repository, no pull request, no deployment.
- Small self-contained tasks, mostly Python, one JavaScript task, one documentation task.
- Same refactor task run on both Flash and Nano, which is why 11 runs cover 10 task types.
- When a task asked for tests, execution results and test counts were read in the interface.

What was noted for each run: what the model understood, where it got stuck, whether tests really ran, edge cases handled, and whether review found real problems.

## Honest limits

- One run per task and model, except the shared refactor. No variance measurement yet. See [volatility.md](volatility.md).
- Classic exercises. They do not prove behaviour on a large real repository, a long agentic loop, or a production codebase.
- No timing comparison. Response times were not measured in a controlled way.
- No token or cost comparison.
- Prompts in [prompts.md](prompts.md) are faithful reconstructions of the tasks, not exact transcripts.
- Screenshots are a sample from the test morning, not one screenshot per run.
- Results describe what was seen in the interface that morning. Preview models can change.
