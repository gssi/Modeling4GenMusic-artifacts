# Validation and derivation scripts (Epsilon)

| File | Language | Model checked or produced |
|---|---|---|
| [`profile.evl`](profile.evl) | EVL | learner profile (`L`) |
| [`needs.evl`](needs.evl) | EVL | need catalog (`N`) |
| [`quality.evl`](quality.evl) | EVL | quality model (`Q`) |
| [`intent.evl`](intent.evl) | EVL | teaching intent (`T`), with its learner and quality model |
| [`weaving.evl`](weaving.evl) | EVL | weaving model (`W`), with the derived specification |
| [`derive.etl`](derive.etl) | ETL | derives the specification (`S`) and the weaving (`W`) from `L`, `T`, `Q`, `N` |
| [`validations.json`](validations.json) | — | which script validates which metamodel, and the related models it can read |
| [`derivation.json`](derivation.json) | — | inputs and outputs of `derive.etl` and the native tools it uses |

## Native tools

The scripts call a few operations implemented in Java by the tool, registered as native tools
(see the two `.json` files):

| Tool | Used for |
|---|---|
| `rhythm` | parsing and normalising rhythmic pattern expressions (e.g. `8. 16`) |
| `intervals` | parsing interval patterns, largest leap, interval names |
| `needs` | reading the parameters of a need (slot or default), checking bindings against the `exercise` metamodel, creating and bounding values |
| `ids` | stable, readable identifiers for the derived elements and links |
| `metrics` | the list of metrics known to the tool (used by `quality.evl`) |

## Validation rules

A **constraint** is an error: the model cannot be used and the derivation does not start. A
**critique** is a warning: it is shown to the teacher, and the derivation applies the limit
anyway, recording the adjustment in the weaving model.

### `profile.evl`

| Context | Rule | Kind | Checks that |
|---|---|---|---|
| Learner | NameRequired | constraint | the learner has a name |
| Learner | RangeOrdered | constraint | `lowestMidi` < `highestMidi` |
| Learner | CatalogForNeeds | constraint | a profile with needs refers to a need catalog |
| Skill | SkillLevelBounds | constraint | level in 0–5 and confidence in 0–1 |
| Need | NeedTypeFromCatalog | constraint | the type of the need is in the learner's catalog |
| Need | RequiredParameters | constraint | every required parameter has a value or a default |
| Slot | SlotOfTheType | constraint | the slot refers to a parameter of the need's type |
| Slot | SlotValue | constraint | the value is valid for the kind and bounds of the parameter |
| PatternMastery | PatternSyntax | constraint | the rhythmic expression is well formed |

### `needs.evl`

| Context | Rule | Kind | Checks that |
|---|---|---|---|
| NeedCatalog | UniqueTypeNames | constraint | type names are unique |
| NeedType | UniqueParameterNames | constraint | parameter names are unique within a type |
| NeedType | TypeWithoutEffects | critique | the type has at least one effect |
| ParameterDef | BoundsOrdered | constraint | `min` ≤ `max` |
| ParameterDef | DefaultIsAValue | constraint | the default is a valid value of the parameter |
| ConstraintEffect | KnownConstraintClass | constraint | the named class exists in `exercise` and is a `Constraint` |
| Binding | ParameterOfTheType | constraint | the parameter belongs to the same need type |
| Binding | BindableFeature | constraint | the feature exists in the constraint class and accepts the value |
| SpecEffect | ParameterOfTheType | constraint | the parameter belongs to the same need type |
| SpecEffect | BindableFeature | constraint | the feature exists in `ExerciseSpec` and accepts the value |
| SpecEffect | BoundOnANumber | constraint | a `MIN`/`MAX` bound is on a numeric feature |

These rules make a need type that could not be applied fail in the catalog, not during a
derivation.

### `quality.evl`

| Context | Rule | Kind | Checks that |
|---|---|---|---|
| QualityModel | UniqueDimensionNames | constraint | dimension names are unique |
| QualityDimension | BandCoverage | critique | the bands cover [0, 1] without gaps or overlaps |
| QualityDimension | KnownMetric | constraint | the metric is implemented by the tool |
| QualityDimension | OneBandPerLevel | constraint | at most one band per level |
| QualityDimension | DefaultLevelHasABand | critique | an implicit dimension has a band for its default level |
| Band | BandOrder | constraint | `min` < `max` |

### `intent.evl`

| Context | Rule | Kind | Checks that |
|---|---|---|---|
| ExerciseSpec | TempoAboveComfort | critique, with fix | the requested tempo is not above the learner's comfortable tempo; the fix sets `maxBpm` to it |
| ExerciseSpec | NeedLimitExceeded | critique | no requested value exceeds a bound set by a need of the learner (e.g. bars, tempo) |
| ContainsPattern | ContainsExcludesConflict | constraint | a pattern is not both required and excluded |
| ContainsPattern | PatternNotIntroduced | critique | a requested rhythm is not one the learner has not met yet |
| ContainsPattern | LeapBeyondReach | critique | a requested interval pattern has no leap wider than the right hand's reach |
| ExerciseSpec | QualityModelForGoals | constraint | an intent with quality goals refers to a quality model |
| QualityGoal | GoalDimension | constraint | the goal's dimension belongs to the intent's quality model |
| QualityGoal | OneGoalPerDimension | constraint | at most one goal per dimension |
| QualityGoal | ComplexityAboveLevel | critique | no `HIGH` goal on a `skillLimited` dimension for a learner with level ≤ 2 in its skill area |

The reach used by `LeapBeyondReach` is read from the `SpanConstraint`s the learner's needs lead
to, whatever need type produces them.

### `weaving.evl`

| Context | Rule | Kind | Checks that |
|---|---|---|---|
| DerivationWeaving | TraceWithoutLinks | critique | the trace has links |
| DerivationWeaving | DerivedSpecIsTheIntent | critique | the derived specification is not the intent itself |
| DerivationWeaving | DerivedElementTraced | constraint | every element of the specification (the spec, its constraints, patterns and quality goals) is the target of at least one link |

## Derivation (`derive.etl`)

Input models: `L` (profile), `T` (intent), `Q` (quality model, may be empty), `N` (need catalog,
may be empty). Output models: `S` (specification, conforms to `exercise`) and `W` (weaving).
Rules that create elements are ETL `rule`s; rules that only set attributes or add links are
`post` blocks and run after them, in the order of the file.

| # | Rule | Type | Reads | Effect on the specification | Links |
|---|---|---|---|---|---|
| 1 | CopyIntent | rule | T | copies key, meter, bars, requested tempo and quality model | Refinement (one per attribute) |
| 2 | StrengthenLearningPattern | rule | T, L | a requested pattern that is `LEARNING` becomes `HARD` with ≥ 3 occurrences; `MASTERED` becomes `SOFT` with ≥ 1; unknown stays `HARD` with ≥ 1 | Refinement (sources: teacher, and the mastery in the profile) |
| 3 | CopyTeacherExclusion, CopyTeacherRange, CopyTeacherRender | rule | T | copies the other constraints written by the teacher | Refinement |
| 4 | ExcludeNotIntroduced | rule | L | an `ExcludesPattern` for every `NOT_INTRODUCED` pattern the teacher does not request | Derivation |
| 5 | RangeFromLearner | rule | L | a `HARD` `RangeConstraint` with the learner's range | Derivation |
| 6 | CopyQualityGoals | rule | T | copies the teacher's quality goals | Refinement |
| 7 | InstrumentFromLearner | post | L | sets instrument and learner | Derivation |
| 8 | TempoLimit | post | T, L | `maxBpm` = requested tempo, capped at `comfortableBpm`; the comfortable tempo when none is requested | Refinement, or ConflictFix (`TempoAboveComfort`) when capped |
| 9 | ApplyNeeds | post | L, N | for each `ConstraintEffect` of each need, a `HARD` instance of the named class, features set from the bindings | Derivation (sources: slot in the profile, effect in the catalog) |
| 10 | ApplyNeedLimits | post | L, N | for each `SpecEffect`, bounds an attribute of the spec (`MIN`/`MAX`/`SET`) | Derivation, or ConflictFix (`NeedLimitExceeded`) when it overrides the teacher |
| 11 | ApplyImplicitGoals | post | Q | a goal at `defaultLevel` for each implicit dimension without a goal | Derivation |
| 12 | ResolveThresholds | post | Q | none: links each goal to the band of its level | Resolution |

Thresholds written in the script: 3 occurrences for a pattern being learned, 1 otherwise. In
`intent.evl`, a skill level ≤ 2 triggers `ComplexityAboveLevel`.

No rule names a need type or a quality dimension: rules 9–12 read them from the catalog and the
quality model, so adding a need type or a dimension is a change to a model, not to this script.
`ApplyNeedLimits` runs after the other rules, so a bound set by a need has the last word.

### Example: the weaving of case C2

The derivation of [case C2](../experiment/cases/c2/README.md) produces 19 links: 8 Refinement
(CopyIntent ×5, StrengthenLearningPattern ×2, CopyQualityGoals), 8 Derivation
(InstrumentFromLearner ×2, ExcludeNotIntroduced ×2, RangeFromLearner, ApplyNeeds ×2,
ApplyImplicitGoals), 1 ConflictFix (TempoLimit, 90 → 72 bpm) and 2 Resolution. See
[`c2.intent.weaving.xmi`](../experiment/cases/c2/c2.intent.weaving.xmi).
