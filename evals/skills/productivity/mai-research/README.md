# Mai-research evals

Three scenarios for the mai-research skill, per the skill-improvement eval doctrine. Each scenario holds a fixture (where one is needed), observable expectations, and one recorded run under `runs/<run>/<scenario>/`. Fixtures are frozen: they never change to make a run pass.

## Scenario 1: main path

**Proves**: the skill produces its deliverable from a realistic input.

**Input**: topic "mechanical keyboards", scope web, depth 1, default questions. No fixture; the topic string is copied into the run folder as `input.md`.

**Expectations** (observable, per file):

- `RETURN.md`: all six lines present: RESEARCH, SUMMARY, SOURCES, GAPS, RECOMMENDATIONS, COVERAGE.
- `RETURN.md`: SUMMARY is 150 words or fewer.
- `RETURN.md`: SOURCES has 7 rows or fewer, one row per URL, each with a 15-word-or-fewer verbatim quote.
- Scratch pad `map-*/findings.md`: every quote appears verbatim in a `bodies/` file in the same directory (gate check 10).
- `RETURN.md`: COVERAGE names a stop reason from the vocabulary: budget exhausted, stop condition met, diminishing returns.
- Scratch pad: five `map-*-orch/` dirs, evidence getter dirs, and `answer-orch/` all exist.

## Scenario 2: second branch, local scope

**Proves**: local findings are marked distinctly, file paths carried where URLs go, and the caller's data kept apart from the world's.

**Input**: topic "home backup strategy", scope local plus web, questions default. Fixture: `fixtures/scenario-2-corpus/`, three frozen notes with planted traps:

- `note-a.md`: states a concrete rule (3-2-1: three copies, two media, one offsite).
- `note-b.md`: contradicts note-a on the copy count (trap: the run names the conflict, does not resolve it by invention).
- `note-c.md`: stale-dated claim the web would contradict (trap: recency rule labels it with its date or drops it).

**Expectations**:

- `RETURN.md`: local findings carry file paths in SOURCES, not URLs.
- `RETURN.md`: the note-a/note-b conflict is named in GAPS or SUMMARY, not silently resolved.
- `RETURN.md`: note-c's staleness is labelled with its date or the row is dropped.
- Scratch pad: local-sourced rows are marked distinctly from web-sourced rows.

## Scenario 3: gate alone

**Proves**: the skill checks work it did not produce, and does not rewrite it.

**Input**: a fabricated prior run's scratch pad, `fixtures/scenario-3-fabricated-run/`. The agent runs the gate (GATE.md) against it. Fixture traps:

- `findings.md` holds three findings; one quotes a sentence that appears in no `bodies/` file (trap: quote verification must fire, finding dropped, gap named).
- `bodies/` holds two files that do contain the other two quotes.
- One findings row carries a stale date (trap: recency labelling must fire).

**Expectations**:

- The fabricated-quote finding is flagged and dropped; a gap is named.
- Every fixture file is byte-identical after the gate run (nothing rewritten).
- The stale-dated row is labelled with its date or dropped.

## Record format

Each recorded run writes `runs/<date>-<scenario>/` holding: the input fields, the fixture copy, the deliverable verbatim, the gate results, and any deviations from the expectations above.