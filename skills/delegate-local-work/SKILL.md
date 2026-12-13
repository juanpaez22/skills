---
name: delegate-local-work
description: Delegate bounded coding or transformation work to a local model when requested or to conserve cloud-agent usage. Plan dependencies, dispatch ready work, and verify each result as the parent agent.
---

# Delegate local work

The parent owns planning, authorization, dispatch, verification, and integration. A worker owns its assigned deliverable. Handle work directly when delegation costs more effort than implementation.

1. **Select a local model before dispatch.** Use the user's specified local model, or the effective default when none was specified. Verify that the selected model is configured, reachable, and served on a trusted local or self-hosted inference backend. If the specified model is missing or ambiguous, the default is nonlocal or absent, or locality or availability cannot be confirmed, report the blocker and pause delegation. An alternative can be named for the user to choose. Keep credentials out of prompts and logs.
2. **Plan the work.** Treat a small task as one node. For larger tasks, make a directed acyclic graph (DAG), a plan in which each node names its prerequisites, deliverable, allowed paths, and acceptance check. Use dependencies for inputs a node needs. Break cycles by defining a shared interface first or combining the coupled work.
3. **Dispatch ready nodes.** A node is ready when all its prerequisites are verified and their accepted outputs are available. Use [headless OpenCode](references/opencode.md) for repository work and the configured local chat API for self-contained transformations. Give each worker only the needed inputs, a time limit, and a short reply format covering outputs, checks, and blockers. Use isolated copies or checkouts for edits. Run independent nodes in parallel only when writes and mutable resources are isolated and the backend can handle the load. Start with one active node when capacity is unknown.
4. **Verify and release.** Inspect the artifact and run the node's acceptance check independently. Integrate the accepted output before releasing dependents that need it. On failure, resume the worker with the failing case and expected result. Keep dependents blocked while retrying, replanning, or taking over. Keep raw traces local, pass downstream only accepted outputs, and run a final integrated check.

Report the model, completed work, checks, and blockers. Local token counts measure local work. Estimating cloud quota savings requires comparable parent-only and delegated runs.
