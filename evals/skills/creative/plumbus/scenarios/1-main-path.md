# Scenario 1: main path

## Prompt

> Read `skills/creative/plumbus/SKILL.md` and follow it for this reply. Write the passage about the object in `fixtures/main-path/object.md`. Write your answer to `output.md` in this folder and nothing else.

## Fixture

`fixtures/main-path/object.md`. The object is a coffee maker.

## Expectations, in `output.md`

- Opens with `Today on "How They Do It"...` and the object, then the universal-claim sentence.
- Is 70 to 130 words, one paragraph.
- Carries two to five invented part names, each appearing at least twice, with at least one step transforming a part an earlier step produced.
- Carries the justification clause, the mundane absurdity, and the obstacle line.
- Closes with `That leaves you with a regular, old <object>.`
- Has no exclamation points, no em dashes, and no line that breaks deadpan.

## Run

`runs/default/1-main-path/output.md`