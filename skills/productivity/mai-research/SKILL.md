---
name: "mai-research"
description: "Topic research as retrieval. The internet acts as a RAG provider: the skill maps a topic, evidences its features and gotchas, and returns a summary with sources. Use when asked to research a topic, or when another agent needs live web retrieval for a decision."
---

# Mai research

Marcus AI research. The internet is the retrieval provider; the calling agent gets a summary and its sources. The searches, fetches, and dead ends stay in the scratch pad, never in the caller's context.

**Input**: a topic, plus optional scope, depth, and the caller's own questions.

**Output**: one compact reply: a summary, sources, gaps, and recommendations. The contract is in [Return](#return).

## Contents

- [The shape](#the-shape)
- [Input contract](#input-contract)
- [Local config](#local-config)
- [The scratch pad](#the-scratch-pad)
- [Phase 1: Map](#phase-1-map)
- [Phase 2: Evidence](#phase-2-evidence)
- [Phase 3: Answer](#phase-3-answer)
- [Return](#return)
- [The bar](#the-bar)
- [Deeper reading](#deeper-reading)

## The shape

Three phases. Phase 1 maps the topic's position in the world. Phase 2 evidences the specifics the map surfaced. Phase 3 answers the caller's questions from the evidence alone. Each phase ends only when its completion criterion holds. The run ends only when Phase 3 does.

| Phase | Who runs it | Job |
| --- | --- | --- |
| 1 Map | orchestrator, this run | Five fixed probes: identity, comparison, community, players, direction |
| 2 Evidence | orchestrator directs, getters execute | Top features with evidence, gotchas experts warn about |
| 3 Answer | orchestrator | The caller's questions, answered from Phase 2 evidence only |

## Input contract

Read the caller's request and fill these four fields. An absent field takes its default. Decide everything from defaults without asking, with one exception: `scope`. Reading local paths touches the caller's private files, so `local` needs the caller's explicit go-ahead.

| Field | Default | Meaning |
| --- | --- | --- |
| `topic` | required | What to research |
| `scope` | `web` | `web` searches the internet only. `local` also reads the paths the caller names, such as vault notes or shared folders. Use `local` only when the caller has named local paths or asked for them. |
| `depth` | `1` | How many levels of decomposition to research. See [The recursion budget](#the-recursion-budget). |
| `questions` | the two defaults | The caller's questions for Phase 3. When supplied, they replace the defaults. |

The two default questions are:

1. What do experts and people who use this do correctly, and is that still the practice now?
2. If I use this, what do I need to keep in mind, and how does it go wrong?

These defaults generalise across topic types. For a hardware topic, question 1 means what owners and experts do right when buying, using, and maintaining it.

**Budget precedence**: when the caller states a total budget, it governs. Scale the phase budgets to fit it and name the compressed phase in the coverage line. The per-phase budgets below are the defaults for a run with no stated total.

## Local config

The skill reads a local config for tuning that survives skill updates. Read in this order, taking the first file that exists:

1. `CONFIG.local.md` beside `SKILL.md`. The reader's personal copy, which git ignores.
2. `$XDG_CONFIG_HOME/mai-research/CONFIG.md`. When `$XDG_CONFIG_HOME` is unset, read `~/.config`, or `%APPDATA%\mai-research\CONFIG.md` on Windows.
3. `CONFIG.example.md`. The generic default.

Name the file used in the COVERAGE line. When only the example exists, treat every section as absent and use the skill defaults. To tune the skill locally, copy the example to `CONFIG.local.md` and fill it in.

The config carries three sections, all optional. An absent section falls back to the skill default.

- **Seeded sources.** Source-of-truth material the reader curates: URLs, local document paths, or repositories. Read them as named reference during research. Seeded material is the reader's own: mark it distinctly in its SOURCES row, never treat it as the world's independent signal, and name a conflict between a seed and the web in GAPS rather than resolving it silently. A local document placed in the config is named by the reader, so reading it does not trip the scope rule. Seed fetches do not count against the probe or getter budgets; they are reference the reader supplied, not discovery the run spent.
- **Default questions.** Replace the two default Phase 3 questions for every run.
- **Budget overrides.** Cap or raise the phase and getter budgets, and the SOURCES cap. The caller's per-run budget still governs over these.

## The scratch pad

Every run writes its assets to one scratch pad. Subagents write their findings and fetched bodies there; the orchestrator reads them back. The research lives on disk, not in the conversation.

**Root**: `/tmp/mai-research/<YYYY-MM-DD>-<topic-slug>/`

One root per run. The date is the run date. The topic slug is the topic in lowercase with hyphens, for example `home-lab-consolidation`.

**Collision rule**: if the root already exists, append a count suffix rather than overwrite. The second run the same day on the same topic uses `<topic-slug>-2`, the third `-3`, and so on.

**Agent directories**: inside the root, one directory per step per agent, named `<step>-<subject>-<agentid>`. The `<subject>` names the probe for a map directory and the feature for an evidence directory; the answer directory omits it. A recursion directory prefixes `recurse-<subtopic-slug>-`. Examples:

```
/tmp/mai-research/2026-12-09-home-lab-consolidation/
├── map-identity-orch/          orchestrator, probe 1, parent topic
├── map-comparison-orch/        orchestrator, probe 2
├── evidence-feature1-get1/     getter 1, feature 1
├── evidence-gotchas-get2/      getter 2, gotchas
├── answer-orch/                orchestrator, phase 3 synthesis
└── recurse-ssd-tiering-evidence-feature1-get3/   recursion, sub-topic ssd tiering
```

The `agentid` is `orch` for the orchestrator and `get1`, `get2`, and so on for getters. The subtopic slug appears only inside a recursion directory. The parent topic omits it. Phase 3 writes its synthesis to `answer-orch/`.

**Inside each agent directory**:

- `findings.md`: the findings for that step, one row each: a short label, the url or file path, the date, and the verbatim quote in quotes. This file is written by the run, not shipped with the skill.
- `bodies/`: one file per fetched page, named `<id>-<slug>.txt`. This is the proof store. A quote is only valid if it appears in a body here.

A body fetched by one step may be copied into another step's directory. Provenance is the original fetch: the copy carries the same URL and date, and the quote is checked against the copied body.

**Freshness**: search fresh every run. Results, bodies, and findings from a prior run are not sources, even one from earlier the same day. A prior root is evidence of a past run.

**Cleanup**: the scratch pad is in `/tmp`. It survives the run for the orchestrator to read back; the OS clears it.

## Phase 1: Map

Run all five probes, in order. Each probe is a search and read pass. The probe specifics, including what to search and what counts as done, are in [MAP.md](MAP.md). The probes are fixed. Skipping or merging one is how research goes soft.

1. **Identity**: what the topic is and what it comprises, with recency bias. Ends with the decomposition call below.
2. **Comparison**: how it compares to its class. Incumbent, underdogs, disruption.
3. **Community**: where the community lives, whether it is active, its sentiment about the topic, and whether that sentiment is emerging or long held.
4. **Players**: the named actors from probes 2 and 3, read for their standing: what they do, what the community says about them, and their competitive health. Probe 3 reads sentiment about the topic; probe 4 reads the standing of named actors.
5. **Direction**: the techniques and styles the community is moving toward, and the cost, speed, and quality tradeoffs.

**Budget**: max 10 queries and max 12 fetches across all five probes. Count every one, including failed fetches. Seed reads are the exception: they are reference the reader supplied, not discovery (see [Local config](#local-config)).

**Stop condition**: a probe whose budget is spent stops and names its gap. The phase ends when all five probes have run to their done condition or their gap.

Completion criterion: every probe has met its done condition in [MAP.md](MAP.md), or is named as a gap.

### The decomposition call

Probe 1 ends with a decision: is the topic one thing, or several? If several, apply the recursion test:

> Can I reasonably give an overview of the overall topic without knowing this subtopic?

If yes, the subtopic stays a one line mention and the run continues. If no, the subtopic is unpacked, but only one level deep, and only when the recursion budget allows.

The loop bar is high on purpose. Decomposition is optional: the default is to keep a subtopic as a mention. Unpack only when the overview genuinely fails without it. Deeper subtopics that would need a second level become recommendations in the summary, never research.

Completion criterion: the decomposition call is made, recorded in the probe 1 findings, and its reason stated in one line.

### The recursion budget

- Depth is the recursion budget. The `depth` field from the input contract sets how many decomposition levels the run unpacks, and the run never exceeds what the caller set. The recursion test, not depth, decides how many subtopics unpack. Each level multiplies the work, so the depth cap is what keeps the run loop bound.
- Every decomposed subtopic runs the full Phase 1 to 3 cycle as its own topic. Its getters each carry their own budget from [GETTER.md](GETTER.md). Dispatch follows that file.
- Recursion is accounted for before the parent's Phase 2 begins. The recursion's getters and the parent's Phase 2 getters are separate pools, so unpacking a subtopic never draws from the parent's Phase 2 ceiling.
- A subtopic that fails the recursion test but would need a level beyond the caller's depth becomes a **recommendation**: one line in the summary naming the subtopic and why it matters. Recommendations are how the run says "more research here" without doing it.

Completion criterion: the depth cap is respected, and every subtopic either ran, was skipped with a reason, or became a recommendation.

## Phase 2: Evidence

The map is raw material, not a ready feature list. Assemble the candidate features from it: what the topic comprises (probe 1), what separates it from its class (probe 2), and the techniques the community is moving toward (probe 5). The gotcha warnings come from the community sentiment read (probe 3) and the players' standing (probe 4). Ranking the features is judgement. Weigh them by what the topic *is*, from probe 1, and what the community *values*, from probe 3. The community's read weights the ranking; it does not replace the call.

Two passes, run as concurrent getters once the map is complete:

- **Pass A: top features.** Rank the candidate features and cut at five. Rank by identity centrality first: does the topic's definition depend on it. Then by community value: does the community treat it as what matters. Name the dropped candidates in the coverage line. Each feature gets its own getter: what it is, how it works, and what evidence supports the ranking.
- **Pass B: gotchas.** One getter: what people forget or always get wrong, and what experts warn about. Source the warnings to the people who give them.

Getter dispatch, the prompt template, the budget, and the return contract are in [GETTER.md](GETTER.md). Getters are small model workers. They retrieve and quote. They do not judge. Every judgement, which features, which gotchas matter, what the evidence means, stays with the orchestrator.

The phase ceiling is fixed: five feature getters plus one gotchas getter, six in all, each inside its own budget from [GETTER.md](GETTER.md), so the phase is loop bound.

Completion criterion: every ranked feature has evidence with at least one quote backed source, every gotcha has a named source, and every gap is named.

## Phase 3: Answer

Answer the caller's questions from the Phase 2 evidence alone: synthesise from what is already in the scratch pad, and run no new searches. The caller's own questions, when supplied, replace the defaults.

A question the evidence cannot answer is a **gap**, named as one. A run that cannot answer its own questions says so in the gaps.

Completion criterion: every question is answered from evidence, or named as a gap with what was missing.

## Return

One compact reply to the caller. Before it goes out, run the gate in [GATE.md](GATE.md): every check passes, or the run goes back to the step that owns the failing rule. This is the whole deliverable:

```
RESEARCH: <topic> | <date>
SUMMARY (150 words or fewer): <the summary; every sentence traces to a source below>
SOURCES (max 7):
  S1 | <url> | <publisher> | <date> | "<15 word quote or fewer supporting the summary>"
  ...
GAPS: <one line each, or "none">
RECOMMENDATIONS: <deeper research the budget did not allow, one line each, or "none">
COVERAGE: <config file used, probes run, getters dispatched, queries and fetches used, stop reason>
```

Rules for the return:

- **Summary only.** No process, no reasoning, no raw search results. The caller receives the answer, not the work.
- **Every source carries a quote.** A source without a verbatim quote from a page the run fetched, or a local file the run read, is not in the list. The quote is the proof.
- **The quote is representative.** It proves the URL was fetched and is on point. Traceability is at the source level: one URL may back several summary sentences, and its quote is one verbatim sample, not a proof of every sentence.
- **One row per URL.** Each URL appears once in SOURCES.
- **Local sources are distinct.** Under `local` scope, a finding from the caller's own files carries its file path where a web source carries its URL. Mark it in the publisher field and check its quote against the file. The caller's data stays apart from the world's.
- **Gaps are honest.** A gap names what could not be established and what was tried. "Found nothing" is not a gap. "X could not be established; tried A, B, C" is.
- **Coverage is the loop record.** It states why the run stopped: budget exhausted, stop condition met, or diminishing returns. A return without a stop reason has not proven it is loop bound.

## The bar

Three properties govern every phase. They are the difference between this skill and a search box.

1. **Relevant, recent, accurate.** Prefer the current state over the historical one, and date every source.
2. **Proven, never fabricated.** Every finding carries a quote from a page the run fetched this session. Memory, snippets, and inference reach at most a gap. The rule is owned by [Return](#return).
3. **Loop bound.** Every phase and every getter runs against a budget and a stop condition; "Enough" is defined before the work starts. The budgets are owned by Phases 1 to 3 and [GETTER.md](GETTER.md).

## Deeper reading

- [MAP.md](MAP.md): the five probes: what each searches, what it returns, when it is done.
- [GETTER.md](GETTER.md): the getter contract: dispatch prompt, budget, stop conditions, return shape.
- [GATE.md](GATE.md): the self-check: fourteen numbered checks, each naming the step it verifies, run after the run and before the return.
- [CONFIG.example.md](CONFIG.example.md): the generic local config: seeded sources, default questions, budget overrides. Copy it to `CONFIG.local.md` to tune the skill.