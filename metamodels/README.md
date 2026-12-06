# Metamodels

Each metamodel is given in Emfatic (`.emf`, the source) and Ecore (`.ecore`, generated). Diagrams
are in [`diagrams/`](diagrams/) (PNG as in the paper, SVG with the full diagram).

| Metamodel | nsURI | Role | Paper |
|---|---|---|---|
| `profile` | `http://music/profile` | the learner | Fig. 3 |
| `needs` | `http://music/needs` | the catalog of need types (type-object level) | Fig. 4 |
| `exercise` | `http://music/exercise` | teaching intent and derived specification | Fig. 5 |
| `quality` | `http://music/quality` | quality dimensions, metrics and bands (type-object level) | Fig. 6 |
| `weaving` | `http://music/weaving` | provenance links of the derivation | Fig. 7 |

## profile

![profile](diagrams/profile.png)

A `Learner` has an instrument, a comfortable tempo (`comfortableBpm`), a range of notes
(`lowestMidi`, `highestMidi`), `Skill`s (area, level 0–5, confidence 0–1), a list of
`PatternMastery` (rhythmic pattern and status `MASTERED`, `LEARNING`, `NOT_INTRODUCED`) and a list of
`Need`s. A need refers to its `NeedType` in a catalog and holds its values as `Slot`s, each bound to
a `ParameterDef` of the type.

## needs

![needs](diagrams/needs.png)

A `NeedCatalog` contains `NeedType`s. A type declares typed parameters (`ParameterDef`: kind
`INTEGER`, `DECIMAL`, `HAND`, `INTERVAL`, `NOTE`, `RHYTHM`; required; bounds; default) and
`Effect`s with a rationale template that uses `{parameter}` placeholders:

- a `ConstraintEffect` creates a constraint of the named class of the `exercise` metamodel and sets
  its features through `Binding`s (from a parameter or a literal);
- a `SpecEffect` bounds an attribute of the specification, combining the current value and the
  parameter with `MIN` (a ceiling), `MAX` (a floor) or `SET`.

The catalog used in the experiment is
[`experiment/cases/shared/default.needs.xmi`](../experiment/cases/shared/default.needs.xmi):

| Need type | Parameters | Effects |
|---|---|---|
| LowVision | minStaffScale | `RenderConstraint` (staff scale) |
| HandSpanLimit | hand, maxStretchSemitones (2–24), handSpanCm | `SpanConstraint` (simultaneous and in-position stretch) |
| ShortAttentionSpan | maxBars | bounds `bars` |
| ReducedMotorSpeed | maxBpm | bounds `maxBpm` |
| VisualCrowding | minStaffScale | `RenderConstraint` and `ExcludesPattern` |
| FiveFingerPosition | lowestMidi, highestMidi | `RangeConstraint` |

## exercise

![exercise](diagrams/exercise.png)

An `ExerciseSpec` (instrument, key, meter, bars, `maxBpm`, `requestedBpm`, learner, quality model)
contains `Constraint`s, `HARD` or `SOFT` with a weight: `ContainsPattern` (with `minOccurrences`),
`ExcludesPattern`, `RangeConstraint`, `RenderConstraint`, `SpanConstraint` (hand,
`maxSimultaneousSemitones`, `maxStretchInPosition`). Patterns have a kind (`RHYTHM`, `INTERVAL`,
`HARMONY`) and an expression. `QualityGoal`s ask for a `LOW`, `MEDIUM` or `HIGH` level on a dimension
of the quality model. The same metamodel describes the teacher's intent and the derived
specification.

## quality

![quality](diagrams/quality.png)

A `QualityModel` for an instrument contains `QualityDimension`s. A dimension names a metric, may be
`implicit` (it applies at its `defaultLevel` when the teacher sets no goal) and `skillLimited` (a
`HIGH` goal is reported when the learner is weak in its `skillArea`), and has one `Band` per level:
an interval of the metric and a hint, the sentence passed to the generator.

The metrics are implemented in the tool; each is a value in [0, 1] computed on the ABC of the
exercise:

| Metric | Definition |
|---|---|
| `shortNoteShare` | share of notes shorter than a quarter note |
| `rhythmVariety` | (number of distinct durations − 1) / 4 (whole, half, quarter, eighth, sixteenth) |
| `meanLeap` | mean absolute interval between consecutive notes, in semitones, divided by 12 |
| `rangeUse` | (highest − lowest pitch) / 24 |
| `noteDensity` | notes per beat, divided by 4 |

Values are clipped to [0, 1]. The quality model of the experiment is
[`experiment/cases/shared/piano.quality.xmi`](../experiment/cases/shared/piano.quality.xmi):

| Dimension | Metric | Implicit | LOW | MEDIUM | HIGH |
|---|---|---|---|---|---|
| RhythmicComplexity | shortNoteShare | yes, LOW | 0–0.3: "Use mostly quarter notes and half notes." | 0.3–0.6: "Mix quarter notes with eighth notes." | 0.6–1: "Use mostly eighth notes and shorter values." |
| MelodicComplexity | meanLeap | yes, LOW | 0–0.35: "Move mostly by step." | 0.35–0.65: "Mix steps with small leaps." | 0.65–1: "Use wide leaps often." |
| Density | noteDensity | no | 0–0.3: "Keep few notes in each bar." | 0.3–0.6: "Fill the bars moderately." | 0.6–1: "Fill every bar with many notes." |

## weaving

![weaving](diagrams/weaving.png)

A `DerivationWeaving` refers to the learner, the intent, the quality model, the need catalog and
the derived specification, and contains `Link`s. A link has one target (an element of the
specification, or one of its attributes when `targetFeature` is set), one or more `SourceEnd`s
(element, optional feature, `Origin`: `PROFILE`, `TEACHER`, `QUALITY_MODEL`, `RULE_DEFAULT`,
`NEED_CATALOG`), the name of the rule that created it and a rationale. Kinds of link:

| Kind | Meaning |
|---|---|
| `Refinement` | an element of the teacher kept in the specification, possibly made more precise |
| `Derivation` | an element created from the profile, the catalog or the quality model |
| `ConflictFix` | a value of the teacher changed to respect a limit; records the critique, the original and the new value |
| `Resolution` | a quality goal connected to the band that defines it |
