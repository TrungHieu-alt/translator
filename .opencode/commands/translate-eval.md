---
description: Run the prompt-tuning loop (max 5 rounds) with the prompt-tuner subagent
agent: prompt-tuner
subagent: true
---

Run your tuning workflow on the current translation prompt: $ARGUMENTS

Follow your workflow and hard limits exactly: only `node evals/run.mjs` via shell, edit only `worker/prompts/**`, max 5 rounds, stop-and-ask rules apply. End with the standard report, including `## Questions for the architect` if anything blocks you or needs the architect's decision.
