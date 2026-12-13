# Headless OpenCode

Check `opencode run --help` for the installed version. Select a reachable local provider and model from local configuration. In OpenCode v2, launch from the isolated workspace and capture machine-readable JSON Lines outside that workspace.

```sh
opencode run --standalone --archived --format json -m PROVIDER/MODEL "$brief" > "$trace"
opencode run --standalone --session "$session_id" --format json -m PROVIDER/MODEL "$feedback" > "$followup_trace"
```

Use isolated configuration and state. Keep the same state directory for follow-ups. Apply a wall-clock timeout through the launcher. Restrict tools to required reads, edits, and commands. Deny external-directory access, network tools, and subagents unless needed and authorized. Keep unrelated credentials and integrations out of the worker environment. Use operating-system isolation if granting arbitrary shell access.

For a small edit, a disposable directory containing only task files keeps permissions simple. Test the rules against a harmless task before granting broader access. In v2, permission rule order matters. Check tool errors even if the process exits successfully. Extract the session ID, final text, and useful status or usage records. Inspect the patch itself before reporting completion.

[OpenCode CLI documentation](https://opencode.ai/docs/cli/) · [OpenCode permissions](https://opencode.ai/docs/permissions/)
