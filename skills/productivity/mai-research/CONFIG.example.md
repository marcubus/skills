# Mai research local config

Your tuning for this skill. Copy this file to `CONFIG.local.md` beside `SKILL.md` and edit it, or put it at `$XDG_CONFIG_HOME/mai-research/CONFIG.md`. Git ignores the local copy, so a skill update never overwrites it. The skill reads the first file that exists and names it in the return.

Every section is optional. An absent section falls back to the skill default.

## Seeded sources

Source-of-truth material the research should consult before and alongside the open web. Each seed is a URL, a local document path, or a repository. Seeded material is yours: it is read as named reference, marked distinctly in the return, and never treated as the world's independent signal. A seed that contradicts the web is named as a conflict, not silently resolved.

```
- https://example.com/trusted-reference | why this source is authoritative
- /path/to/your/notes/topic.md | your own curated notes
- https://github.com/you/topic-repo | a repository to read
```

## Default questions

Replace the two default Phase 3 questions. When present, these replace the skill defaults for every run.

```
1. <your first question>
2. <your second question>
```

## Budget overrides

Cap or raise the run budgets. When present, these replace the skill defaults. The caller's per-run budget still governs over these.

```
phase1: 10 queries, 12 fetches
getter: 6 queries, 8 fetches
sources: 7
```