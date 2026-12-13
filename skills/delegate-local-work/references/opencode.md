# Headless OpenCode

## Verify model selection

- Identify the OpenCode binary/version and execution environment first. Resolve the effective model and provider configuration for the intended project, agent, and environment, including global, project, and runtime overrides. Use the installed version's config inspection when available. `opencode models` can confirm that an exact `provider/model` is available. Inspect only the fields needed and redact secrets.
- Follow the resolved provider to its inference backend. A display label, a model listing, or a loopback address alone cannot establish locality. A local listener may proxy to a cloud service. Identify the serving process or check the trusted server's configuration. If it is a proxy, verify the upstream for the selected model.
- Check reachability and the server-side model ID with the provider's catalog or health endpoint when supported. Pin the verified `provider/model` with `-m` for every worker turn, including retries. Recheck when staging an isolated worker configuration, which can change resolution. Before sending task material, run a tiny synthetic query through that same configuration and confirm the selected route using server logs or equivalent backend evidence. Flag mismatches or unverified routes before dispatch.

[OpenCode configuration](https://opencode.ai/docs/config/) · [OpenCode model selection](https://opencode.ai/docs/models/)

## Launch and resume

Check `opencode run --help` for the installed version. Run from the isolated workspace and capture machine-readable JSON Lines outside it. For OpenCode v2:

```sh
opencode run --standalone --archived --format json -m PROVIDER/MODEL "$brief" > "$trace"
opencode run --standalone --session "$session_id" --format json -m PROVIDER/MODEL "$feedback" > "$followup_trace"
```

Isolate configuration and state between workers. Reuse the same state directory and session ID for follow-ups. Apply a wall-clock timeout. Restrict tools to necessary reads, edits, and commands. Deny external-directory access, network tools, and nested delegation unless needed and authorized. Keep unrelated credentials and integrations out of the worker environment. Use operating-system isolation if granting arbitrary shell access.

For a small edit, copy only task files into a disposable directory. Test the rules against a harmless task before granting broader access. In v2, permission rule order matters. Check tool errors even if the process exits successfully. Extract the session ID, final text, and useful status or usage records. Inspect the patch itself before reporting completion.

[OpenCode CLI documentation](https://opencode.ai/docs/cli/) · [OpenCode permissions](https://opencode.ai/docs/permissions/)
