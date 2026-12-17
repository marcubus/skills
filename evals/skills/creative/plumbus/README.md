# Evals: plumbus

Three scenarios for `skills/creative/plumbus`. The skill never reads this folder.

## Layout

| Path | Holds |
|---|---|
| `scenarios/` | one file per scenario: the prompt, the fixture, the expectations |
| `fixtures/main-path/object.md` | an object to narrate, the main-path task |
| `fixtures/gate/draft.md` | a passage with four planted gate failures |
| `fixtures/no-object/request.md` | a request that names no object |
| `runs/<run>/<scenario>/` | the recorded output of one run |

## Scenarios

| # | Scenario | Proves |
|---|---|---|
| 1 | A passage about a named object | the main path: all ten rules, part reuse, deadpan |
| 2 | A drafted passage with planted defects | the gate catches a part that appears once, a joke, an exclamation point, and a missing closing line |
| 3 | A request with no object | the skill asks for the object instead of inventing one |

## Running

Scenario 2 reads `fixtures/gate/draft.md` and applies the ten rules. The draft fails rule 4 (the gromit appears once), rule 8 (no closing line), and rule 9 (a joke and an exclamation point). The fixed passage passes all ten.

Scenarios 1 and 3 name the real skill folder and their fixture. Recorded runs sit under `runs/default/`.