# C4 — Visual crowding

**Learner.** Sara plays comfortably up to 80 bpm and reads notes from C4 to F5. She has mastered quarter notes, half notes and pairs of eighth notes.

**Needs.**

- *Visual crowding*: Dense notation blurs together: the staff must be enlarged at least 1.8 times and groups of sixteenth notes are avoided.

**Teacher's intent.** The teacher asks for an 8-bar exercise in F major, 3/4, at 76 bpm, with pairs of eighth notes and a medium rhythmic complexity.

**Expected adaptation.** The staff is enlarged and no pair of sixteenth notes appears, even though the teacher asks for some rhythmic variety. Eighth notes are a preference here, because Sara already masters them.

## Files

| File | Content |
|---|---|
| `c4.profile.xmi` | learner profile (input) |
| `c4.intent.xmi` | teaching intent (input) |
| `c4.intent.derived.xmi` | derived exercise specification |
| `c4.intent.weaving.xmi` | weaving model (trace of the derivation) |
| `requirements.json` | requirements read from the specification and the weaving |
| `exercise.abc` | the exercise kept (ABC notation) |
| `result.json` | warnings, checks, every attempt, seed and request sent to the model |

## Validation warnings

None.

## Requirements

| Id | Requirement | Strength | Origin | Rule | Link |
|---|---|---|---|---|---|
| C4-R1 | The exercise is in the key of F major. | required | teacher | CopyIntent | Refinement |
| C4-R2 | The exercise is in 3/4 time. | required | teacher | CopyIntent | Refinement |
| C4-R3 | The exercise is 8 bars long. | required | teacher | CopyIntent | Refinement |
| C4-R4 | The tempo is not faster than 76 beats per minute. | required | teacher | TempoLimit | Refinement |
| C4-R5 | The rhythm eighth note + eighth note occurs at least once. | preferred | teacher, limited/weighted by the profile | StrengthenLearningPattern | Refinement |
| C4-R6 | Every note lies between C4 and F5, both included. | required | learner profile | RangeFromLearner | Derivation |
| C4-R7 | The staff is displayed at least 1.8 times its normal size. | required | need (catalog) | ApplyNeeds | Derivation |
| C4-R8 | The rhythm sixteenth note + sixteenth note never occurs. | required | need (catalog) | ApplyNeeds | Derivation |
| C4-R9 | Rhythmic complexity is medium: “Mix quarter notes with eighth notes”. | preferred | teacher | CopyQualityGoals | Refinement |
| C4-R10 | Melodic complexity is low: “Move mostly by step”. | preferred | quality model | ApplyImplicitGoals | Derivation |

## Generation

- Model: `hf.co/mradermacher/ChatMusician-GGUF:Q4_K_M` via ollama; seed 1292798524.
- Attempts: 1; exercise kept: attempt 1; valid: yes.

Request sent to the model:

```
Human: Using ABC notation, recreate the given text as a musical score.
Meter 3/4
Key F
Note Length 1/8
Tempo 1/4=76
Notes A 8 bar exercise for a beginner piano player. It practises the rhythm cB, used at least 1 times. All notes stay between C4 and F5. It never uses the rhythm c/2B/2. Mix quarter notes with eighth notes. Move mostly by step. </s> Assistant: X:1
T:Exercise
L:1/8
Q:1/4=76
M:3/4
K:F
```

## Checks on the exercise kept

| Check | Blocking | Passed | Message |
|---|---|---|---|
| bars | yes | yes | The exercise has 8 bars, as requested |
| barLength | no | **no** | Bar 8 does not last 3/4 |
| containsPattern | no | yes | The pattern '8 8' occurs 4 times (at least 1 required) |
| range | yes | yes | All notes are within the MIDI range 60–77 |
| excludesPattern | yes | yes | The excluded pattern '16 16' does not occur |
| qualityGoal | no | yes | Rhythmic complexity MEDIUM: shortNoteShare is 0.35, within 0.3–0.6 |
| qualityGoal | no | yes | Melodic complexity LOW: meanLeap is 0.2, within 0.0–0.35 |

## Exercise

```abc
X:1
T:Exercise
L:1/8
Q:1/4=76
M:3/4
K:F
A2 G2 F2 | C4 (DE) | F2 B2 A2 | G4 FG |
A2 G2 F2 | C4 DE | F2 B2 AG | F4 |]
```
