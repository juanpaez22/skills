---
name: delegate-local-work
description: Delegate bounded coding or transformation work to a local model when requested or when conserving cloud-agent usage. Plan, verify, and send targeted follow-ups as the parent agent.
---

# Delegate local work

Choose work with clear acceptance checks and a scope easy to review. Keep the plan, authorization decisions, and final verification with the parent. Handle work directly when delegation would take more effort than implementation.

1. **Choose the interface.** Use [headless OpenCode](references/opencode.md) when the worker needs to inspect or edit a repository. For self-contained transformations, use the configured local chat API with a bounded reply and structured output if supported. Verify the local endpoint and select the model explicitly. Keep authentication out of prompts and logs. Ask before changing live configuration or using a cloud fallback.
2. **Hand off the task.** Use a disposable copy or isolated checkout for edits. Give the worker the outcome, allowed paths, acceptance checks, and reply format. Ask for changed paths, checks, and blockers. Set a time limit and keep detailed traces out of the parent context.
3. **Verify and iterate.** Inspect the actual diff and run independent checks. Correct any execution blocker before retrying. Resume the same worker session with the failing case and expected behavior. Stop on a verified result, repeated failure, or when taking over costs less. Apply verified changes within scope.

Report the worker model, outcome, checks, and remaining limits. A local token count measures local work. Measure quota savings with comparable parent-only and delegated runs.
