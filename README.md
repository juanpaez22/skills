# juanpaez22-skills

A public, version-controlled collection of reusable agent skills. Each skill lives in `skills/<name>/` and starts with a `SKILL.md`. Keep skills tied to one project in that project's `.agents/skills/` directory. See [AGENTS.md](AGENTS.md) for what belongs in this public repository.

## Install a skill

Clone once, then link each skill you want into your global Codex skills directory. A directory symlink points Codex at the checkout, so edits and updates use the same version-controlled files. Open a new Codex session after linking and invoke `$delegate-local-work` to verify discovery.

**macOS, Linux, or WSL**

```sh
git clone https://github.com/juanpaez22/juanpaez22-skills.git
cd juanpaez22-skills
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/delegate-local-work" "$HOME/.agents/skills/delegate-local-work"
```

**Windows PowerShell**

```powershell
git clone https://github.com/juanpaez22/juanpaez22-skills.git
Set-Location juanpaez22-skills
$globalSkills = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $globalSkills | Out-Null
New-Item -ItemType SymbolicLink -Path (Join-Path $globalSkills 'delegate-local-work') `
  -Target (Resolve-Path 'skills/delegate-local-work').Path
```

Windows directory symlinks may require Developer Mode or an elevated shell. For a local checkout, use `-ItemType Junction` in the same command if symlinks require administrator privileges. If the skill is already installed, move the existing copy out of the global skills directories before linking. Install the link in the environment where the parent agent runs. Windows and WSL have separate home directories.

## Add or update a skill

Create reusable public skills under `skills/` in the clone and link each one into the global skills directory. Edit the source in the clone and commit the reviewed changes there. Run `git pull --ff-only` from the clone to update a clean installation.

- Give the skill a precise description that says when to use it. Codex uses the description to select skills before reading their instructions.
- Keep the decisions, workflow, and completion checks in `SKILL.md`. Link directly to supporting material and say when to read it so routine runs load only what they need.
- Encode deterministic work in a script when it eliminates repeated reasoning or prevents drift. Add examples only when they resolve ambiguity.
- Try a representative request and inspect the result. Review staged changes for private data before committing.

[Codex skills documentation](https://learn.chatgpt.com/docs/build-skills) · [Anthropic skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
