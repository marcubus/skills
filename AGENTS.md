# Agent notes

Skills live in `skills/<bucket>/<skill>/SKILL.md`, where the bucket is `productivity` or `creative`. Each skill is a self-contained folder. `SKILL.md` may point at reference files in the same folder, so install the whole folder.

Install routes:

- `npx skills@latest add marcubus/skills` for any supported agent.
- `.claude-plugin/` for the Claude Code, Codex, and Copilot plugin marketplaces.
- `scripts/install.sh` for a local checkout, into any agent skill directory via one or more `--dest` paths.

## Add or change a skill

1. Create or edit `skills/<bucket>/<name>/SKILL.md`, where the bucket is `productivity` or `creative`.
2. Quote the `name` and `description` frontmatter values. An unquoted colon and space breaks YAML parsing, and the installer skips the skill.
3. Add the path to the `skills` array in `.claude-plugin/plugin.json`.
4. Add the skill to its bucket `README.md` and the top-level `README.md`.
5. Add evals under `evals/skills/<bucket>/<name>/`.
6. Run `npx skills@latest add . --list` and check the skill appears.

## Style

Write plain prose. Keep em dashes out. Use short sentences and active voice.
