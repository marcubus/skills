# Skills

[![License: MIT](https://img.shields.io/github/license/marcubus/skills)](LICENSE)
![Latest release](https://img.shields.io/github/v/release/marcubus/skills)
![CI](https://github.com/marcubus/skills/actions/workflows/ci.yml/badge.svg)

Agent skills for any agent with a skill loader. One command installs the whole set, and every skill ships a gate and evals, so quality is checked, not promised. Maintained by Marcus Ford.

- Works in Claude Code, Codex, Copilot, Gemini, OpenCode, and any agent that reads a skill folder.
- One command installs the set, or a single skill with `--skill`.
- Every skill carries a gate and evals. Rules run in CI on every commit.
- Two buckets: `productivity` for workflow tools, `creative` for writing and style.

## Try it

Install, then invoke a skill by name:

```bash
npx skills@latest add marcubus/skills
```

```text
/prompt-engineer from the public dataset of US county populations, list the ten largest counties
```

The reply leads with one line naming the model and type, then the finished
prompt you can paste as-is. This is a real run of that request:

```text
Target: Claude, one-shot prompt.
Assumptions: latest Census Bureau estimates, rank by total population, Alaska boroughs count as counties.

You are a data analyst with deep knowledge of US Census Bureau population estimates.
The audience is a general reader who wants a quick, accurate answer. They know no demography and care about the correct names and figures. Keep the register plain and factual.

Context: The US Census Bureau publishes county population estimates each year. The ten largest counties by population are stable from year to year, led by Los Angeles County, California.

Task: List the ten largest US counties by total population, using the latest Census Bureau county population estimates.

Output format: A numbered list from 1 to 10. Each line gives the county name, the state, and the population figure with its estimate year.
Tone and register: Plain and factual.
Style: Simple words, short sentences, active voice, no em dashes, no semicolons, no rhetorical negation, no triads.
Constraints: Rank by total population only, because "largest" means population here. Include the population figure on each line, because a bare list hides the scale. Do not add commentary beyond the list, because the reader wants the answer fast.

Respond in English. Begin directly with the list.
Before submitting, verify: the list has exactly ten entries, each has a county, a state, and a population figure, and the ranking is in descending order of population.
```

The model returns:

```text
1. Los Angeles County, California: 9,694,934 (2025 estimate)
2. Cook County, Illinois: 5,194,625 (2025 estimate)
3. Harris County, Texas: 5,045,026 (2025 estimate)
4. Maricopa County, Arizona: 4,689,558 (2025 estimate)
5. San Diego County, California: 3,282,248 (2025 estimate)
6. Orange County, California: 3,149,507 (2025 estimate)
7. Miami-Dade County, Florida: 2,802,029 (2025 estimate)
8. Dallas County, Texas: 2,661,397 (2025 estimate)
9. Kings County, New York: 2,653,963 (2025 estimate)
10. Riverside County, California: 2,544,916 (2025 estimate)
```

Start with [docs/install.md](docs/install.md) for every platform, or jump to the [skill tables](#skills) below.

## Install

### Any agent, one command

```bash
npx skills@latest add marcubus/skills
```

The command picks agents interactively. Add `-a <agent>` to preselect one, `-g` for a global install, and `--skill <name>` for a single skill. To update, run `npx skills@latest update`, then re-run `add` for new skills.

Skills live under `skills/<bucket>/<skill>/`, where the bucket is `productivity` or `creative`. The `skills.sh` installer reads that layout directly. The `.claude-plugin/` manifests expose the same set to Claude Code, Codex, Copilot, and VS Code as a plugin marketplace.

## Skills

### User-invoked

These skills run only when you type the name.

| Skill | Description |
| --- | --- |
| [adr](skills/productivity/adr/SKILL.md) | Writes one architecture decision record as a new record, an in-place edit, an amendment or a successor. Reviews a record against twenty-one checks and fixes only the editorial defects. |
| [bullshit](skills/productivity/bullshit/SKILL.md) | Fact-checks a response claim by claim: a verdict and its evidence for each, then an audit of its own annotations for the same failures. |
| [deep-research](skills/productivity/deep-research/SKILL.md) | Researches a question into one cited report that stands alone. Fans each axis into several queries, keeps an evidence ledger with a quote per source, and names its gaps and conflicts. |
| [plumbus](skills/creative/plumbus/SKILL.md) | Writes one short deadpan passage in the voice of the "How They Do It" plumbus segment, narrating how any object is made with invented part names. |
| [podcast-host-personas](skills/productivity/podcast-host-personas/SKILL.md) | Builds one gated, machine-readable host persona. Use it when a show needs a first host, a second host that must not sound like the first, or a revision. |
| [podcast-script](skills/productivity/podcast-script/SKILL.md) | Turns a report or raw notes into a podcast script and the plain text for kokoro-tone, kokoro-fastapi, kokoro-raw, or ElevenLabs. Covers solo, two-host, and panel shows. |
| [policy-review](skills/productivity/policy-review/SKILL.md) | Reads a privacy policy or terms of service against a personal posture. Flags data training, reuse, sharing, and rights gaps in a short summary with recommendations. |
| [prompt-engineer](skills/productivity/prompt-engineer/SKILL.md) | Turns a rough request into one finished prompt for a target AI model. Also critiques, tests, and improves prompts. |
| [skill-improvement](skills/productivity/skill-improvement/SKILL.md) | Reviews an existing agent skill and takes it to a fixed bar: contract, gate, evals, audit. Run it deliberately, not mid-task. |
| [stoneman](skills/productivity/stoneman/SKILL.md) | Compresses every reply to payload only. Code, paths, errors, numbers, and negations stay verbatim. Apache-2.0, derived from ultracave. |

### Model-invoked

These skills fire on their own when the task fits. Type the name to run one directly.

| Skill | Description |
| --- | --- |
| [prompt-engineer](skills/productivity/prompt-engineer/SKILL.md) | Turns a rough request into one finished prompt for a target AI model. Also critiques, tests, and improves prompts. |

## Evals

Evals are test scenarios that verify each skill works correctly in real use cases. Each eval includes:
- A scenario description with input data
- Expected output or success criteria  
- Recorded run results showing the skill's actual behaviour

Evals live outside the skill folders to keep them versioned separately from the skill code itself. This allows continuous testing without modifying the skills being tested.

See [evals/README.md](evals/README.md) for details on how evals are structured and how to add new ones.

## Rules

Rules are automated checks that ensure each skill meets quality standards before release. Each rule verifies:
- The skill can be executed without errors
- Documentation is complete and consistent
- Style guidelines are followed (no em dashes, semicolons, rhetorical negation)
- All referenced files exist and links work
- No secrets or sensitive data are exposed

Rules run automatically in CI on every commit. They catch issues early so problems don't reach users.

See [scripts/check.py](scripts/check.py) for the full rule set and how to add new ones.

## Community

- [GitHub Issues](https://github.com/marcubus/skills/issues). Best for: bugs, a skill that misbehaves, and ideas for a new skill.
- [Security advisories](https://github.com/marcubus/skills/security/advisories/new). Best for: anything that could expose a credential. See [SECURITY.md](SECURITY.md).
- [Releases](https://github.com/marcubus/skills/releases) and [CHANGELOG.md](CHANGELOG.md). Best for: what changed and when.

## Contributing and license

Read [CONTRIBUTING.md](CONTRIBUTING.md) to add or change a skill. `make check` must pass before review. This repository is MIT licensed, except `stoneman`, which is Apache-2.0 and derived from ultracave. See [LICENSE](LICENSE).

## Attribution

Original concept by Marcubus. This implementation provides a structured skill system with intent-based technique selection, model-specific adaptations, automated validation gates, and eval-driven quality assurance.