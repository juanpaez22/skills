# Working in this public repository

- Commit only reusable skills and material safe for public redistribution. Private or personal material must never enter Git history, including credentials, private hostnames and endpoints, account details, unpublished project information, personal instructions, local configuration, real prompts, traces, and outputs containing private data. Use synthetic examples and placeholders. Keep machine-specific settings and private overrides outside this checkout.
- Put a skill that depends on a single repository's conventions, paths, or tools in that repository's `.agents/skills/` directory. Keep this collection portable across projects.
- Create shared skills in `skills/<name>/SKILL.md` and use per-skill directory symlinks for global discovery. Commit the source directories. Keep machine-local links outside the checkout.
- Keep the description specific enough to select the skill. Put essential decisions and completion checks in the main file. Link optional detail at the point of use. Review the staged diff and validate the skill before committing.
