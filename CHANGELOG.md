# Changelog

All notable changes to this repository are recorded here.

Versions use CalVer in the form `YYYY.MM.MICRO`. `MICRO` starts at `0` each
month and increments per release; tags are prefixed with `v`. `VERSION` holds
the current release, and the release workflow refuses a tag that disagrees with
it.

## [2026.12.0]

### Added

- `prompt-engineer`: grounding, action-truth, veracity, and vagueness constraint rules in Step 3, with gate checks 20 to 23
- `prompt-engineer`: regression eval runs for all three scenarios after the gate change
- `reviews/prompt-engineer.md`: the skill-improvement gauntlet report

### Changed

- `prompt-engineer`: Step 3 constraint rules co-located and bound to its completion criterion
- README `Try it` worked example refreshed with the grounded run

## [2026.11.4]

### Added

- `prompt-engineer`, `deep-research`, `podcast-host-personas`, `podcast-script`, `policy-review`, `adr`: added Install sections with ZIP drag-and-drop instructions for Copilot Chat, Claude Code/Chat, and Gemini CLI
- Release workflow creates distribution package with individual skill ZIPs in flat structure

### Changed

- Removed redundant `docs/install.md`; install instructions now live in each skill's README
- Updated hosted assistants documentation to mention ZIP drag-and-drop as primary install method

## [Unreleased]

### Added

- `stoneman`: compresses every reply to payload only. Fragments, one word when
  one word is enough, each fact once, while code, commands, paths, error
  strings, numbers, and negations stay verbatim. Adds a Thinking section the
  upstream skill does not have: one-step tasks are decided in one pass,
  multi-step tasks are reasoned in full and only the output compressed. Plain
  prose returns for security warnings, irreversible actions, and questions.
  Apache-2.0, derived from ultracave, with its own LICENSE and NOTICE; the rest
  of the repository stays MIT. Includes an inline pre-send check and four eval
  scenarios.
- `create-diagram`: draws one Excalidraw diagram that argues a point. The
  agent writes a plan (shape, tiers, roles, edges), and `scripts/diagram`
  compiles it to `.excalidraw` JSON with derived coordinates, fixed ports,
  deterministic seeds and colours bound to one palette. A 28-check gate runs
  before any render, including token closure, contrast floors, crossings,
  shared runs, ports, page box and determinism. The renderer is real Excalidraw
  in a cached headless browser, so a render is offline after one setup. Includes
  eight reference files, a seed palette, a worked plan, tests per mechanical
  check, and three eval scenarios with clean and broken scenes.

### Changed

- Install docs list the common agent routes. The README covers OpenCode,
  Claude Code, Codex, Copilot, Gemini CLI, Cursor, Amp, and Pi instead of
  repeating only one or two agents.
- Eval records use neutral `runs/default` paths and a Run column. Skill and
  eval docs no longer name a harness as the runtime.
- Skill examples use portable paths instead of a fixed home or temporary
  directory, and an eval report no longer carries an absolute workspace path.
- The installer discovers skills without GNU-only `find` and `sort` flags,
  expands Windows profile variables, and falls back to copying when symlinks
  are unavailable.
- Skill gates use portable hash, timestamp, temporary-file, and file-search
  commands. Config lookup adds `%APPDATA%` and `%LOCALAPPDATA%` fallbacks on
  Windows, and the install docs state the Linux, macOS, and Windows shell
  requirements.
- Skill workflows call the agent's web search, fetch, and file tools first.
  Local commands are optional checks rather than the default route, and
  `deep-research` no longer instructs `curl`. Every gate gives the agent-tool
  route first and the shell command as its fallback.
- Every gate now leads with the agent's file or search operation and the
  result that proves the check passed, and keeps the shell command as the
  equivalent fallback. This covers `adr`, `deep-research`,
  `podcast-host-personas`, `podcast-script`, `policy-review`,
  `prompt-engineer`, and `skill-improvement`. New gates must name the agent
  operation first and the command second.

## [2026.11.3] - 2026-11-19

### Added

- `bullshit`: annotates a turn response claim by claim with one of five verdicts —
  supported, contested, weak, bullshit, unverified — each resting on a verbatim
  quote from a body fetched in the session, then audits its own annotations for
  the same failures. Carries the tier scale, the origin test, the absence test
  and an eighteen-check gate; a self-published vendor benchmark needs an
  independent origin. Three eval scenarios with fixtures and recorded runs.

## [2026.11.2] - 2026-11-18

### Added

- `prompt-engineer`: an `INSTALL.md` for hosted assistants with no skill loader.
  Names the eight files to upload, the instruction block that points at them
  rather than restating them, the per-platform constraints, and a verification
  request. Agent routes stay in `docs/install.md`.
- `adr`: writes one architecture decision record, amends, supersedes or edits
  a proposed one, and reviews a record by check number. Triage on three
  conditions, an interview capped at three rounds of three questions, a house
  shape with an optional-section ladder, a lifecycle where `accepted` means
  implemented, and a nineteen-check gate with commands that run against a
  fixture pair. Four eval scenarios.

### Changed

- `scripts/install.sh` is agent agnostic: pass one or more `--dest` paths
  instead of choosing a fixed target. The fixed targets are gone, and the
  install docs no longer name a particular host layout.

### Fixed

- `scripts/check.py` skipped eval fixtures in the link check. A fixture is a
  synthetic repository, so a link it deliberately leaves unresolved is content
  under test, not a broken document.
- `docs/install.md` named four skills where the repository has seven. The list
  is gone, so the page points at `skills/productivity/` instead of caching a
  count that moves.

## [2026.11.1] - 2026-11-17

### Added

- `deep-research`: researches a question into one cited report that stands
  alone. Seven steps, two evidence tables with a verbatim quote per claim,
  query fan-out with intent routing, anti-SEO and primary-source rules, a
  twelve-check gate with a shell ledger block, and an output path override
  that stays local.
- `policy-review`: reads a privacy policy, terms of service, EULA, or cookie
  notice against a personal data posture. Six gates and eleven preferences,
  a phrase catalogue mapped to posture IDs, an Australian regulatory map, and a
  reply that names the worst flag and calls nothing a show
  stopper. The posture lives in a gitignored `POSTURE.local.md`, so personal
  detail never reaches the repository.
- `skill-improvement`: a fourth gauntlet reviewer for voice (R10 to R14), R14
  for an idea that should collapse to one leading word, audits A20 and A21,
  laws 9 and 10, and a lens pass after the gauntlet exits.

### Changed

- `podcast-script`: kokoro-tone renders a long episode in capped requests,
  breaking at pauses then turn boundaries, repeating the sticky voice and rate
  at every seam, and recording the split in the notes.

## [2026.11.0] - 2026-11-14

First tagged release. The repository is now four skills with evals, a single
installer, and plugin manifests for the Claude Code, Codex, and Copilot
marketplaces.

### Added

- `podcast-host-personas`: builds one gated, machine-readable host persona per
  show. A 29-check gate, a persona schema with 35 rules, a generator procedure,
  four worked examples, and a local gitignored persona store.
- `podcast-script`: turns a report or raw notes into a spoken script and the
  plain text a text-to-speech model reads, for solo, two-host and panel shows,
  targeting kokoro-tone, kokoro-fastapi, kokoro-raw and ElevenLabs.
- `prompt-engineer`: writes, revises, or critiques a prompt for a resolved
  target model, with per-model mechanics for Claude, GPT/Copilot, Gemini,
  DeepSeek and Qwen.
- `skill-improvement`: reviews an existing skill and takes it to a fixed bar
  through three reviewer rounds, a numbered gate, and an eval suite.
- Evals for every skill under `evals/skills/productivity/`, outside the skill
  folders, with fixtures and recorded runs.
- `scripts/install.sh`, with targets for local agent skill directories.
- `.claude-plugin/` manifests so the repository installs as a plugin in the
  Claude Code, Codex, and Copilot marketplaces.
- `scripts/check.py` and `make check`: frontmatter, manifest, link, version,
  secret and local-only checks, run in CI on every push and pull request.
- CalVer release flow: `VERSION`, this changelog, an annotated `vYYYY.MM.MICRO`
  tag, and a release workflow that verifies the tag and publishes notes.

### Changed

- Skills moved to `skills/productivity/<skill>/` and evals to
  `evals/skills/productivity/<skill>/`, so the skill folder holds only what the
  agent reads.
- Review reports are local and gitignored. They are a snapshot of one audit and
  go stale as the skill moves.

### Removed

- The root `productivity` compatibility symlink and the `CLAUDE.md` symlink.
  `AGENTS.md` is the one agent-notes file.
