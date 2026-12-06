# C3 — Short attention span and reduced motor speed

**Learner.** Marco reads notes from C4 to C5 and has mastered quarter notes and half notes. In general he is comfortable up to 90 bpm.

**Needs.**

- *Short attention span*: An exercise must not be longer than 4 bars.
- *Reduced motor speed*: His movements are slower: the tempo must not exceed 60 bpm.

**Teacher's intent.** The teacher asks for an 8-bar exercise in C major, 4/4, at 100 bpm, that practises pairs of eighth notes.

**Expected adaptation.** Both requests exceed Marco's limits: the exercise should be shortened to 4 bars and slowed down to 60 bpm.

## Files

| File | Content |
|---|---|
| `c3.profile.xmi` | learner profile (input) |
| `c3.intent.xmi` | teaching intent (input) |
| `c3.intent.derived.xmi` | derived exercise specification |
| `c3.intent.weaving.xmi` | weaving model (trace of the derivation) |
| `requirements.json` | requirements read from the specification and the weaving |
| `exercise.abc` | the exercise kept (ABC notation) |
| `result.json` | warnings, checks, every attempt, seed and request sent to the model |

## Validation warnings

- `NeedLimitExceeded` (warning): Short attention span: the exercise does not exceed 4 bars (requested: 8); Reduced motor speed: the tempo does not exceed 60 bpm (requested: 100): the derivation will apply the limit of marco
- `TempoAboveComfort` (warning): The requested tempo (100 bpm) exceeds the comfortable tempo of marco (90 bpm)

## Requirements

| Id | Requirement | Strength | Origin | Rule | Link |
|---|---|---|---|---|---|
| C3-R1 | The exercise is in the key of C major. | required | teacher | CopyIntent | Refinement |
| C3-R2 | The exercise is in 4/4 time. | required | teacher | CopyIntent | Refinement |
| C3-R3 | The exercise is 4 bars long. | required | need (catalog) | CopyIntent, ApplyNeedLimits | ConflictFix (8 → 4) |
| C3-R4 | The tempo is not faster than 60 beats per minute. | required | need (catalog) | TempoLimit, ApplyNeedLimits | ConflictFix (90 → 60) |
| C3-R5 | The rhythm eighth note + eighth note occurs at least once. | required | teacher | StrengthenLearningPattern | Refinement |
| C3-R6 | Every note lies between C4 and C5, both included. | required | learner profile | RangeFromLearner | Derivation |
| C3-R7 | Rhythmic complexity is low: “Use mostly quarter notes and half notes”. | preferred | teacher | CopyQualityGoals | Refinement |
| C3-R8 | Melodic complexity is low: “Move mostly by step”. | preferred | quality model | ApplyImplicitGoals | Derivation |

## Generation

- Model: `hf.co/mradermacher/ChatMusician-GGUF:Q4_K_M` via ollama; seed 879728911.
- Attempts: 1; exercise kept: attempt 1; valid: yes.

Request sent to the model:

```
Human: Using ABC notation, recreate the given text as a musical score.
Meter 4/4
Key C
Note Length 1/8
Tempo 1/4=60
Notes A 4 bar exercise for a beginner piano player. It practises the rhythm cB, used at least 1 times. All notes stay between C4 and C5. Use mostly quarter notes and half notes. Move mostly by step. </s> Assistant: X:1
T:Exercise
L:1/8
Q:1/4=60
M:4/4
K:C
```

## Checks on the exercise kept

| Check | Blocking | Passed | Message |
|---|---|---|---|
| bars | yes | yes | The exercise has 4 bars, as requested |
| barLength | no | yes | Every bar lasts 4/4 |
| containsPattern | yes | yes | The pattern '8 8' occurs 2 times (at least 1 required) |
| range | yes | yes | All notes are within the MIDI range 60–72 |
| qualityGoal | no | **no** | Rhythmic complexity LOW: shortNoteShare is 0.35, outside 0.0–0.3 |
| qualityGoal | no | yes | Melodic complexity LOW: meanLeap is 0.14, within 0.0–0.35 |

## Exercise

```abc
X:1
T:Exercise
L:1/8
Q:1/4=60
M:4/4
K:C
E3 F G2 A2 | (GF) D2 C2 CC | E3 F G2 A2 | c4 c2 c2 |]
```
