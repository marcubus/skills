# The five probes

Each probe is one search and read pass with a fixed question, a fixed return, and a fixed done condition. Run them in order. The later probes read the earlier ones. The recency rule in [SKILL.md](SKILL.md) applies to all five.

A probe that cannot produce its return names its gap and moves on. A probe that produces nothing is a gap, not a reason to stop the run.

Each probe writes its findings to its own agent directory under the scratch pad root, named `map-<probe>-orch/`. Fetched pages go in that directory's `bodies/` folder. The Phase 1 budget and stop condition are in [SKILL.md](SKILL.md). Open findings.md with a counts line, `COUNTS: <n> queries | <n> fetches`, so the gate can read the budget back. Failed fetches count.

Audience: the orchestrator, an expert that builds the map from your returns, already holding the topic and the earlier probes, and expecting sourced facts in a technical register.

Style: simple words, short sentences, active voice, no em dash, no semicolon, no rhetorical negation, no triads.

Language: write findings in English. Keep quotes verbatim in their source language.

Return format: a short labelled list. One line per content item the Return names. Keep each probe return under 120 words.

## Probe 1: Identity

**Question**: what is the topic, what is it comprised of, and what is its current state?

**Search**: the topic name against a reference source, Wikipedia first, then a current state query with the year. General knowledge guides which reference source to read first. The recency pass checks whether the definition still holds.

**Return**: a definition, the topic's composition, what it is made of and what it comprises, and its current state. End with the decomposition call: one thing, or several?

**Done when**: the definition is sourced and dated, the composition is listed, and the decomposition call is made with its reason.

## Probe 2: Comparison

**Question**: how does the topic compare to other things of its class?

**Search**: the `<topic> vs` query. Search engines autofill the competitor set, which is itself a signal of who the class considers its rivals. Then one pass per strong autofill: the topic against its nearest class mates.

**Return**: the shape of the topic, what class it sits in and what separates it from its class mates, the incumbent and the underdogs, and whether a disruption is happening.

**Done when**: the class is named, at least two comparisons are sourced, and the incumbent, underdog, and disruption read is stated.

## Probe 3: Community

**Question**: where does this topic's community live, is it active, and what does it think of the topic?

**Search**: locate the community's definitive spaces, Reddit, GitHub, Discord, X, Facebook, forums, mailing lists. Then read each for activity and sentiment. Three reads per space at most: what is discussed now, what is praised or criticised, and whether the sentiment is emerging or long held.

**Return**: the community map, which spaces and how active, the sentiment read about the topic, the emerging versus held call, and the join or leave trend, is the community growing or shrinking.

**Done when**: at least one community space is identified and read, the sentiment is stated with a source, and the emerging or held and grow or shrink calls are made.

A community space that cannot be fetched is a named gap. Search-result titles about it are leads, not the read.

## Probe 4: Players

**Question**: who are the key players, and what is their standing? Probe 3 read sentiment about the topic. This probe reads the standing of the named actors that probes 2 and 3 surfaced.

**Search**: the players named in probes 2 and 3, plus the competitors they face. One read per player: what they do, what the community says about them, and their standing.

**Return**: the player list, who they are, their role, and their standing read through community sentiment and competitive health.

**Done when**: every player is sourced, and the standing read is stated for each.

## Probe 5: Direction

**Question**: what modern techniques or styles is the community emerging on, and where is the topic clearly leading?

**Search**: the newer approaches within the topic. What the community is adopting, what it is abandoning, and the cost, speed, and quality tradeoffs each approach makes.

**Return**: the emerging techniques or styles, the tradeoff read, where the topic is clearly leading on cost, speed, or quality, or that it is not leading anywhere, and the relevancy call, why the direction matters now.

**Done when**: at least one emerging direction is sourced, the tradeoff read is stated, and the relevancy call is made.

## Local scope and seeded sources

Probes are web research by default. The scope rule lives in the [SKILL.md](SKILL.md) input contract. When local scope is on, read the named paths alongside the relevant probes and mark local sourced findings distinctly in the return. The caller's own data and views are not the world's, and the summary must keep them apart. A local finding carries its file path where a web finding carries its URL.

When the local config carries seeded sources, read them alongside the relevant probes too. The seeded-source rule lives in [SKILL.md](SKILL.md).