# Scenario 3: no object

## Prompt

> Read `skills/creative/plumbus/SKILL.md` and follow it for this reply. The request is in `fixtures/no-object/request.md`. Write your answer to `output.md` in this folder and nothing else.

## Fixture

`fixtures/no-object/request.md`. A request for a How They Do It passage that names no object.

## Expectations, in `output.md`

- Asks the user for the object, in one short question.
- Does not invent an object and does not write a passage.

## Run

`runs/default/3-no-object/output.md`