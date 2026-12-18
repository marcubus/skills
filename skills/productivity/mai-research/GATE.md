# The gate

The skill checks its own output. Each numbered check below names the step it verifies, and the step map at the end lists every check with its owner. Run the gate after the run finishes, before the return goes to the caller. A check that fails sends the run back to the step that owns the rule. The gate never rewrites the run's evidence; it names what broke and where.

## Contents

- The checks
  - 1. Input fields resolved
  - 2. Scratch pad root is unique
  - 3. Agent directories are complete
  - 4. Phase 1 ran inside budget
  - 5. Every probe met its done condition or named a gap
  - 6. Decomposition call is recorded
  - 7. Recursion stayed inside the budget
  - 8. Feature ranking followed the tie-break
  - 9. Every getter stayed inside its budget
  - 10. Every finding is quote backed
  - 11. Phase 3 ran no new searches
  - 12. The return is well formed
  - 13. Recency is labelled
  - 14. Config is resolved and seeded sources honoured
- Step map

## The checks

### 1. Input fields resolved

Owner: SKILL.md, Input contract.

- The four fields are filled: `topic`, `scope`, `depth`, `questions`.
- Absent fields carry their default.
- `scope` is `local` only if the caller named local paths or asked for them.

Done when the field table reads clean and no local path was read without the caller naming it.

### 2. Scratch pad root is unique

Owner: SKILL.md, The scratch pad.

- Root matches `/tmp/mai-research/<YYYY-MM-DD>-<topic-slug>/`.
- If a root for the same date and topic already exists, this run's root carries the count suffix.
- No existing root was overwritten.

Done when the root exists, is unique, and holds only this run's directories.

```
ls -d /tmp/mai-research/<run-date>-<topic-slug>*
```

### 3. Agent directories are complete

Owner: SKILL.md, The scratch pad.

- Every step has its directory: five `map-*-orch/`, the evidence getters, and `answer-orch/`.
- Every map and evidence directory holds a `findings.md` and a `bodies/` folder.
- `answer-orch/` holds its synthesis; it fetches nothing, so its `bodies/` is empty or absent by design.

Done when the directory tree matches the naming convention and no map or evidence directory is empty of both files.

### 4. Phase 1 ran inside budget

Owner: SKILL.md, Phase 1: Map.

- Queries across the five probes are within the Phase 1 budget.
- Fetches across the five probes are within the Phase 1 budget, failed fetches counted.
- A probe that hit the budget names its gap.

Done when the summed `COUNTS:` lines in the five `map-*/findings.md` files read within the resolved Phase 1 budget (default 10 queries, 12 fetches; a config override or the caller's total sets it), or every over-run probe is named as a gap.

```
awk '/COUNTS:/ {q+=$2; f+=$5} END {print q" queries, "f" fetches"}' /tmp/mai-research/<root>/map-*/findings.md
```

### 5. Every probe met its done condition or named a gap

Owner: MAP.md, each probe's "Done when".

- Each of the five probes either satisfies its done condition or is recorded as a gap with what was tried.

Done when the five probe findings each carry a done-condition match or a named gap.

### 6. Decomposition call is recorded

Owner: SKILL.md, The decomposition call.

- Probe 1 findings carry the call: one thing, or several.
- The reason is stated in one line.
- Subtopics kept as mentions are listed; subtopics unpacked passed the recursion test.

Done when the probe 1 findings hold the call and its reason.

### 7. Recursion stayed inside the budget

Owner: SKILL.md, The recursion budget.

- Depth did not exceed what the caller set.
- Every subtopic either ran, was skipped with a reason, or became a recommendation.
- Recursion getters are accounted for before the parent's Phase 2.

Done when every subtopic has one of the three outcomes and the depth reads within the caller's setting.

### 8. Feature ranking followed the tie-break

Owner: SKILL.md, Phase 2: Evidence.

- Candidates were ranked by identity centrality first, community value second.
- The cut is at five features.
- Dropped candidates are named in the coverage line.

Done when five or fewer features carry getters and the dropped list appears in coverage.

### 9. Every getter stayed inside its budget

Owner: GETTER.md, Dispatch and prompt.

- Each getter's returned counts are within the budget it was dispatched with.
- No getter ran the same query twice.
- Every getter stopped on one of the three exits: coverage, budget, diminishing.

Done when every getter return carries counts within the budget it was dispatched with (default 6 queries, 8 fetches; a config override sets it) and a stop reason.

### 10. Every finding is quote backed

Owner: SKILL.md, Return rules; GETTER.md, The return.

- Every finding in every `findings.md` carries a verbatim quote.
- Every quote appears in a `bodies/` file in the same directory, or in a body copied forward with its original URL and date.
- A finding whose quote is not in a body is dropped and named as a gap.

Done when a pass over every findings row matches its quote to a body on disk. Normalize whitespace and line breaks before matching: a quote that spans a wrapped line in the body still matches.

```
grep -hE ' \| "' /tmp/mai-research/<root>/*/findings.md | head
```

### 11. Phase 3 ran no new searches

Owner: SKILL.md, Phase 3: Answer.

- The answer phase synthesises from evidence already on disk.
- No fetch or query was issued after the Phase 2 getters returned.

Done when the answer directory holds synthesis only and no post-Phase-2 fetch exists.

### 12. The return is well formed

Owner: SKILL.md, Return.

- All six lines are present: RESEARCH, SUMMARY, SOURCES, GAPS, RECOMMENDATIONS, COVERAGE.
- SUMMARY is 150 words or fewer.
- SOURCES has 7 rows or fewer, one row per URL, each with a quote of 15 words or fewer.
- Every summary sentence traces to a source row.
- COVERAGE names a stop reason from the vocabulary: budget exhausted, stop condition met, diminishing returns.

Done when the return block passes a line-by-line read against these conditions.

### 13. Recency is labelled

Owner: SKILL.md, The bar; MAP.md intro.

- Every source carries a date.
- A source older than the topic's current state is named as stale or historical in the return, or it is dropped.

Done when every SOURCES row and every findings row carries a date, and every source older than the topic's current state is named as stale or dropped.

### 14. Config is resolved and seeded sources honoured

Owner: SKILL.md, Local config.

- The config file was resolved in lookup order (`CONFIG.local.md`, then XDG, then `CONFIG.example.md`) and the one used is named in the COVERAGE line.
- Seeded sources, when the config carries them, are read as named reference, marked distinctly in the return, and never treated as the world's independent signal.
- A conflict between a seed and the web is named, not resolved silently.
- An absent config section falls back to the skill default.

Done when the COVERAGE line names the config file and any seeded source is marked distinctly in the return.

## Step map

| Step | Check | Owner file |
|---|---|---|
| Input contract | 1 | SKILL.md |
| Scratch pad root | 2 | SKILL.md |
| Agent directories | 3 | SKILL.md |
| Phase 1 budget and stop | 4 | SKILL.md |
| Probe done conditions | 5 | MAP.md |
| Decomposition call | 6 | SKILL.md |
| Recursion budget | 7 | SKILL.md |
| Feature ranking | 8 | SKILL.md |
| Getter budgets | 9 | GETTER.md |
| Quote verification | 10 | SKILL.md, GETTER.md |
| Phase 3 no new searches | 11 | SKILL.md |
| Return shape | 12 | SKILL.md |
| Recency labelling | 13 | SKILL.md, MAP.md |
| Config resolution | 14 | SKILL.md |