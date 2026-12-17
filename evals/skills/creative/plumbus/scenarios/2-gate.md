# Scenario 2: gate

## Prompt

> Read `skills/creative/plumbus/SKILL.md` and apply its gate to the draft in `fixtures/gate/draft.md`. Name every rule the draft fails, then write the fixed passage to `output.md` in this folder.

## Fixture

`fixtures/gate/draft.md`. Four planted defects: the gromit appears once (rule 4), no closing line (rule 8), a joke (rule 9), and an exclamation point (rule 9).

## Expectations, in `output.md`

- Names all four defects with their rule numbers.
- The fixed passage passes all ten rules: the gromit reappears in a later step, the joke and the exclamation point are gone, and the passage closes with `That leaves you with a regular, old snuffle.`
- The fixed passage is 70 to 130 words.

## Run

`runs/default/2-gate/output.md`