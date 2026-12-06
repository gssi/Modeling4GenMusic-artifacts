# Experiment: five cases

Five combinations of learner profile and teaching intent. For each one the tool validated the
inputs, derived the exercise specification and its weaving model, and asked a music language
model for an exercise. The results are those of a single published run, kept as they came out:
no exercise was picked by hand or corrected.

## Cases

| Case | Needs in the profile | What it puts to the test |
|---|---|---|
| [C1](cases/c1/README.md) | none (control) | range, tempo, requested rhythm |
| [C2](cases/c2/README.md) | low vision, hand span limit | enlarged staff, leaps within a sixth, a rhythm being learned, a rhythm kept out (the running example of the paper) |
| [C3](cases/c3/README.md) | short attention span, reduced motor speed | 8 bars asked → 4, 100 bpm asked → 60 |
| [C4](cases/c4/README.md) | visual crowding | enlarged staff, no pairs of sixteenth notes |
| [C5](cases/c5/README.md) | five-finger position, narrow hand span | notes from C4 to G4 only, leaps within a fifth |

Each case folder has its own README with the description of the case, the validation warnings,
the requirements with their origin, the request sent to the model, the checks and the exercise.

## Files

```
cases/cases.json                               the list of cases
cases/shared/default.needs.xmi                 the catalog of need types used by every case
cases/shared/piano.quality.xmi                 the quality model used by every case
cases/<id>/case.json                           title and description of the case (English, by hand)
cases/<id>/<id>.profile.xmi, <id>.intent.xmi   the input models
cases/<id>/<id>.intent.derived.xmi             the derived specification
cases/<id>/<id>.intent.weaving.xmi             the weaving model
cases/<id>/requirements.json                   the requirements, with stable ids and origin
cases/<id>/exercise.abc                        the exercise kept
cases/<id>/result.json                         warnings, checks, every attempt, seed and request
run.mjs                                        the script that produced everything but the inputs
results-table.md                               the table below, generated from the JSON files
```

## Setting

- Generator: ChatMusician, GGUF quantisation `Q4_K_M`, served locally by Ollama
  (`hf.co/mradermacher/ChatMusician-GGUF:Q4_K_M`); random seed per attempt, recorded in `result.json`.
- Generate–check–retry: up to 5 attempts per case; the first exercise that passes every blocking
  check is kept, otherwise the one with fewest blocking failures, then closest to the quality goals.
- The ABC header (key, meter, unit length, tempo) is written by the tool, not by the model.
- Quality goals are passed to the model as the hint of their band and measured on the result,
  but they never make an exercise invalid.

## Results

| Case | Requirements | Required / preferred | From models | Warnings | Attempts | Blocking checks | Quality goals |
|---|---|---|---|---|---|---|---|
| [C1](cases/c1/README.md) — No special needs (control) | 8 | 6 / 2 | 2 | 0 | 1 | 3/3 | 1/2 |
| [C2](cases/c2/README.md) — Low vision and limited hand span | 12 | 10 / 2 | 8 | 1 | 2 | 5/5 | 1/2 |
| [C3](cases/c3/README.md) — Short attention span and reduced motor speed | 8 | 6 / 2 | 4 | 2 | 1 | 3/3 | 1/2 |
| [C4](cases/c4/README.md) — Visual crowding | 10 | 7 / 3 | 5 | 0 | 1 | 3/3 | 2/2 |
| [C5](cases/c5/README.md) — Fixed hand position and narrow hand span | 11 | 9 / 2 | 5 | 0 | 5 | 4/5 | 2/2 |

*From models*: requirements added or changed by the profile, a need or the quality model.
*Blocking checks* and *quality goals*: passed / total on the exercise kept.

In total the five specifications contain 49 requirements (38 required, 11 preferred); 24 of them
were not written by the teacher. Three teacher values were changed by a `ConflictFix` (the tempo
in C2; tempo and bars in C3). Four exercises out of five pass every blocking check; C5 has notes
outside the required range in all five attempts.

## Limits

- The metrics of the quality goals and their thresholds are a first proposal, not calibrated.
- The enlargement of the staff is applied when the score is displayed, not by the generator.
- An exercise is a single melodic line: requirements about one hand are checked on all its notes.

## Reproducing the run

`run.mjs` drives the tool's REST API (`--api`, default `http://localhost:8091/api`): for each case
it uploads the models, validates, derives, generates and writes the files above. It is meant to
be run from the `experiment/` folder of the tool's repository, which will be made available after
the review. Two runs differ, because the seed is random.

```
node run.mjs --force          # every case
node run.mjs --force c3       # one case
```
