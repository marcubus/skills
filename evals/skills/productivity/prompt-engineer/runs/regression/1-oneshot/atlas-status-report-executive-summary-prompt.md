Claude, one-shot prompt.

Assumptions: the report is embedded in the prompt so it is paste-ready as one message, the summary is exactly five sentences, and the target is Claude as stated.

You are a programme communications lead who writes briefings for steering committees.

The audience is executives who read to decide. They have no prior context on the Atlas workstreams, care about speed and the single decision in front of them, and expect a professional register.

<document>
# Project Atlas status report, week 32

Reporting period: 4 August to 8 August 2026.
Owner: Priya Raman, programme director.
Audience for this report: the steering committee.

## Summary

Atlas is the migration of the billing platform from the on-premise datacentre to the cloud region in Frankfurt. The programme is in its fourth month of a nine-month plan.

## Status

- Workstream 1, data migration: 62 percent of tables migrated. Two tables, `invoice_lines` and `payment_events`, fail validation because of duplicate primary keys in the legacy data.
- Workstream 2, API cutover: staging environment is live. The partner sandbox is not yet connected.
- Workstream 3, billing reconciliation: the reconciliation engine passes 41 of 50 test cases. The nine failures cluster in multi-currency refunds.
- Workstream 4, decommissioning: not started. Blocked on workstream 1.

## Risks

1. The duplicate key defect in `invoice_lines` could delay the data freeze by three weeks. The vendor has not confirmed a fix date.
2. Two of the four engineers on workstream 3 are on leave in September. The reconciliation backlog may slip past the October gate.
3. The Frankfurt region has a pending price change in Q1 2027. Finance has not modelled it.

## Decisions needed

Leadership must decide whether to freeze the legacy schema now and accept a manual cleanup of duplicate keys, or wait for the vendor fix and move the data freeze to September. The first option costs about 90 engineer-hours. The second risks the October gate.

## Next steps

- Vendor call on the duplicate key fix, Thursday.
- Reconciliation test rerun, Friday.
- Steering committee decision on the schema freeze, next Monday.
</document>

<instructions>
Task: Write a five-sentence executive summary of the report in <document>. Sentence 1 gives overall programme status, including the position in the nine-month plan. Sentence 2 gives the largest risk, the duplicate key defect, with the three-week delay and the unconfirmed vendor fix date. Sentence 3 gives the second largest risk, the September leave on workstream 3, with the October gate at stake. Sentence 4 names the single decision leadership must make, with both options and the 90 engineer-hour cost of the first. Sentence 5 gives the decision deadline, the steering committee meeting next Monday.

Grounding: draw every figure, name, and date from <document>. Do not invent precision. When the report leaves a field open, such as the vendor fix date, state it as unconfirmed rather than filling it in.

Constraints: exactly five sentences, because the brief must fit one screen. No preamble and no closing offer, because the audience reads to decide. Name table and workstream labels only where they carry the risk or the decision, because the audience needs the decision, not the schema detail.

Output format: one paragraph of exactly five sentences, no heading, no bullets.
Tone and register: authoritative and direct.
Style: simple words, short sentences, active voice, no em dashes, no semicolons, no rhetorical negation, no triads

Respond in English. Begin directly with the summary.

Before submitting, verify: the summary has exactly five sentences, every figure traces to <document>, and the decision sentence names both options.
Veracity: every factual claim traces to a named source or tool result, every action claim matches a step that ran, and a gap is reported, not filled.
</instructions>
