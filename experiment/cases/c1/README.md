# C1 — No special needs (control)

**Learner.** Anna is a beginner pianist with no recorded needs. She plays comfortably up to 96 bpm and reads notes from C4 to G5. She has mastered quarter notes and half notes.

**Needs.** none (control case).

**Teacher's intent.** The teacher asks for an 8-bar exercise in C major, 4/4, at 80 bpm, that practises pairs of eighth notes.

**Expected adaptation.** Nothing in the profile overrides the request: the exercise should simply stay in Anna's range and contain the requested rhythm.

## Files

| File | Content |
|---|---|
| `c1.profile.xmi` | learner profile (input) |
| `c1.intent.xmi` | teaching intent (input) |
| `c1.intent.derived.xmi` | derived exercise specification |
| `c1.intent.weaving.xmi` | weaving model (trace of the derivation) |
| `requirements.json` | requirements read from the specification and the weaving |
| `exercise.abc` | the exercise kept (ABC notation) |
| `result.json` | warnings, checks, every attempt, seed and request sent to the model |

## Validation warnings

None.

## Requirements

| Id | Requirement | Strength | Origin | Rule | Link |
|---|---|---|---|---|---|
| C1-R1 | The exercise is in the key of C major. | required | teacher | CopyIntent | Refinement |
| C1-R2 | The exercise is in 4/4 time. | required | teacher | CopyIntent | Refinement |
| C1-R3 | The exercise is 8 bars long. | required | teacher | CopyIntent | Refinement |
| C1-R4 | The tempo is not faster than 80 beats per minute. | required | teacher | TempoLimit | Refinement |
| C1-R5 | The rhythm eighth note + eighth note occurs at least once. | required | teacher | StrengthenLearningPattern | Refinement |
| C1-R6 | Every note lies between C4 and G5, both included. | required | learner profile | RangeFromLearner | Derivation |
| C1-R7 | Rhythmic complexity is low: “Use mostly quarter notes and half notes”. | preferred | teacher | CopyQualityGoals | Refinement |
| C1-R8 | Melodic complexity is low: “Move mostly by step”. | preferred | quality model | ApplyImplicitGoals | Derivation |

## Generation

- Model: `hf.co/mradermacher/ChatMusician-GGUF:Q4_K_M` via ollama; seed 1952560628.
- Attempts: 1; exercise kept: attempt 1; valid: yes.

Request sent to the model:

```
Human: Using ABC notation, recreate the given text as a musical score.
Meter 4/4
Key C
Note Length 1/8
Tempo 1/4=80
Notes A 8 bar exercise for a beginner piano player. It practises the rhythm cB, used at least 1 times. All notes stay between C4 and G5. Use mostly quarter notes and half notes. Move mostly by step. </s> Assistant: X:1
T:Exercise
L:1/8
Q:1/4=80
M:4/4
K:C
```

## Checks on the exercise kept

| Check | Blocking | Passed | Message |
|---|---|---|---|
| bars | yes | yes | The exercise has 8 bars, as requested |
| barLength | no | **no** | Bar 8 does not last 4/4 |
| containsPattern | yes | yes | The pattern '8 8' occurs 10 times (at least 1 required) |
| range | yes | yes | All notes are within the MIDI range 60–79 |
| qualityGoal | no | **no** | Rhythmic complexity LOW: shortNoteShare is 0.56, outside 0.0–0.3 |
| qualityGoal | no | yes | Melodic complexity LOW: meanLeap is 0.16, within 0.0–0.35 |

## Exercise

```abc
X:1
T:Exercise
L:1/8
Q:1/4=80
M:4/4
K:C
c3 d e2 f2 | g6 ed | c2 BA G2 AB | cB AG E2 G2 |
c2 cd e2 f2 | g6 ed | c2 BA G2 AB | A4 z2 |]
```
