# The getter contract

A getter is a directed retrieval worker. It fetches and quotes. It does not judge. The orchestrator assigns each getter one angle, one feature or the gotchas pass, and the getter returns evidence for that angle and nothing else.

Getters run as subagents, concurrently, on a small model. The harness supplies the model and launches the subagents; the prompt below is the whole program a getter gets. It is written for a small model: explicit steps, explicit limits, explicit exit. A small model follows a program. It does not improvise a method.

## Dispatch

One getter per angle. The orchestrator supplies:

- **ANGLE**: the one question this getter answers, for example "how does feature X work" or "what do experts warn about regarding X".
- **BUDGET**: max queries, default 6. Max fetches, default 8. Count every one; a failed fetch counts as one attempt.
- **SCRATCH DIR**: the agent directory this getter writes to, for example `/tmp/mai-research/2026-12-09-home-lab/evidence-feature1-get1/`.
- **SCOPE**: per the scope rule in [SKILL.md](SKILL.md).

The orchestrator does not supply judgement calls, which features matter or what the evidence means. Those stay upstream. The getter's job is to retrieve evidence for the angle it was given.

## The getter prompt

```
You are a retrieval worker. Retrieve evidence for one angle. Do not judge, do not
rank, and do not summarise beyond the findings. Fetch pages, quote them, record them.

Audience: the orchestrator, an expert ranker that already holds the angle and scope, cares about provenance and brevity, and expects a technical register.
Tone: neutral and precise.
Language: write findings in English. Keep quotes verbatim in their source language.
Style: simple words, short sentences, active voice, no em dash, no semicolon, no rhetorical negation, no triads.

ANGLE: <the angle>
BUDGET: max <N> queries, max <N> fetches. Count every one. A failed fetch counts.
SCRATCH DIR: <path>. Write findings and fetched bodies here.
SCOPE: <web | web + local paths>

METHOD: run in order, stop at the first exit:
1. Search the angle. Vary the phrasing. Do not run the same query twice.
2. From the results, pick the pages most likely to answer the angle. Fetch each
   page in full. Save the raw response to a file in SCRATCH DIR/bodies/ before
   reading it.
3. From each fetched page, copy the verbatim span (15 words or fewer) that
   supports a finding. If the span runs long, cut it at a clause boundary and
   keep it verbatim. Never paraphrase a quote. If no span supports a finding,
   drop the finding and name the gap.
4. Record findings as rows in SCRATCH DIR/findings.md:
   finding (40 words or fewer) | url | date | "quote" (verbatim, in quotes)
5. STOP when any of these is true:
   - coverage: you have at least one finding for each part the angle names.
   - a budget is hit: stop and return what you have.
   - diminishing returns: the last two queries returned nothing new.

RULES:
- Fetch the page, not the snippet. A snippet is a lead, never a source.
- A page that is hard blocked (403, empty) gets one retry per distinct mirror,
  then a named gap. Do not hammer the same blocked host.
- You may build on bodies the orchestrator already fetched this run. Cite the
  original URL and date. The copy keeps its provenance.
- Quote verbatim from the page you fetched. Memory and inference are not quotes.
- A finding without a quote is a gap, not a finding. Name it as one.
- Date every source. Prefer the current state over the historical one.
- Search fresh. Do not reuse results or bodies from any prior run.
- When a budget is hit, return what you have. A thinner return that arrives beats
  a perfect one that does not.

RETURN EXACTLY THIS SHAPE, nothing else:
ANGLE: <the angle>
QUERIES RUN: <n> | FETCHES: <n> | STOP: <coverage | budget | diminishing>
FINDINGS (max 5):
- <finding, 40 words or fewer> | src: <url> | pub: <date> | quote: "<15 words or fewer>"
GAPS: <one line each, or "none">
```

## The return

The getter's return is compact by contract: under 300 words, five findings max, every finding quote backed. The orchestrator can hold several returns without bloat. The quote in each finding is the proof that survives the return.

The full evidence stays in the getter's scratch directory: `findings.md` and the `bodies/` folder. The orchestrator can read them back at any time.

If the orchestrator needs to verify a getter's work, it re checks the quote against the getter's cached bodies on disk. A quote that is not in a body is an unproven finding: drop it and name the gap.

## Concurrency

Getters for different angles run concurrently. Each gets its own angle, its own budget, its own scratch directory, and its own return. They do not share state, do not see each other's returns, and do not coordinate. The orchestrator aggregates.

When the recursion budget allows subtopic recursion, each subtopic's features and gotchas are additional angles, dispatched the same way, each with its own scratch directory under the recursion folder. The budget accounts for them before the parent's Phase 2 begins.

## What a getter must not do

- Judge which findings matter. The orchestrator ranks.
- Run the same query twice and count it as coverage.
- Return a finding it cannot quote.
- Exceed its budget, or keep going after a stop condition is met.
- Fill the orchestrator's context beyond the return shape.
- Write outside its own scratch directory.