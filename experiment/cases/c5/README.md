# C5 — Fixed hand position and narrow hand span

**Learner.** Luca plays comfortably up to 84 bpm. He can read notes from C4 to G5 and has mastered quarter notes and half notes.

**Needs.**

- *Five-finger position*: His hand does not move on the keyboard: all notes stay under the five fingers, from C4 to G4.
- *Hand span limit*: His right hand opens comfortably up to a perfect fifth (7 semitones).

**Teacher's intent.** The teacher asks for an 8-bar exercise in C major, 4/4, at 72 bpm, that practises pairs of eighth notes.

**Expected adaptation.** Although Luca can read up to G5, every note should stay between C4 and G4, with no leap wider than a fifth.

## Files

| File | Content |
|---|---|
| `c5.profile.xmi` | learner profile (input) |
| `c5.intent.xmi` | teaching intent (input) |
| `c5.intent.derived.xmi` | derived exercise specification |
| `c5.intent.weaving.xmi` | weaving model (trace of the derivation) |
| `requirements.json` | requirements read from the specification and the weaving |
| `exercise.abc` | the exercise kept (ABC notation) |
| `result.json` | warnings, checks, every attempt, seed and request sent to the model |

## Validation warnings

None.

## Requirements

| Id | Requirement | Strength | Origin | Rule | Link |
|---|---|---|---|---|---|
| C5-R1 | The exercise is in the key of C major. | required | teacher | CopyIntent | Refinement |
| C5-R2 | The exercise is in 4/4 time. | required | teacher | CopyIntent | Refinement |
| C5-R3 | The exercise is 8 bars long. | required | teacher | CopyIntent | Refinement |
| C5-R4 | The tempo is not faster than 72 beats per minute. | required | teacher | TempoLimit | Refinement |
| C5-R5 | The rhythm eighth note + eighth note occurs at least once. | required | teacher | StrengthenLearningPattern | Refinement |
| C5-R6 | Every note lies between C4 and G5, both included. | required | learner profile | RangeFromLearner | Derivation |
| C5-R7 | Every note lies between C4 and G4, both included. | required | need (catalog) | ApplyNeeds | Derivation |
| C5-R8 | No two notes played together by the right hand are further apart than 7 semitones (perfect fifth). | required | need (catalog) | ApplyNeeds | Derivation |
| C5-R9 | No melodic leap between two consecutive notes is wider than 7 semitones (perfect fifth), so the right hand never has to change position. | required | need (catalog) | ApplyNeeds | Derivation |
| C5-R10 | Melodic complexity is low: “Move mostly by step”. | preferred | teacher | CopyQualityGoals | Refinement |
| C5-R11 | Rhythmic complexity is low: “Use mostly quarter notes and half notes”. | preferred | quality model | ApplyImplicitGoals | Derivation |

## Generation

- Model: `hf.co/mradermacher/ChatMusician-GGUF:Q4_K_M` via ollama; seed 1675016163.
- Attempts: 5; exercise kept: attempt 2; valid: no.

Request sent to the model:

```
Human: Using ABC notation, recreate the given text as a musical score.
Meter 4/4
Key C
Note Length 1/8
Tempo 1/4=72
Notes A 8 bar exercise for a beginner piano player. It practises the rhythm cB, used at least 1 times. All notes stay between C4 and G4. It is a single melodic line without chords, with no leap wider than 7 semitones. Move mostly by step. Use mostly quarter notes and half notes. </s> Assistant: X:1
T:Exercise
L:1/8
Q:1/4=72
M:4/4
K:C
```

## Checks on the exercise kept

| Check | Blocking | Passed | Message |
|---|---|---|---|
| bars | yes | yes | The exercise has 8 bars, as requested |
| barLength | no | yes | Every bar lasts 4/4 |
| containsPattern | yes | yes | The pattern '8 8' occurs 2 times (at least 1 required) |
| range | yes | yes | All notes are within the MIDI range 60–79 |
| range | yes | **no** | 24 notes are outside the MIDI range 60–67 (the exercise goes from 67 to 79) |
| handSpan | yes | yes | There are no simultaneous notes: the right hand span (7 semitones, perfect fifth) is respected |
| positionChanges | no | yes | No change of position of the right hand: there are no melodic leaps beyond 7 semitones (perfect fifth) |
| qualityGoal | no | yes | Melodic complexity LOW: meanLeap is 0.18, within 0.0–0.35 |
| qualityGoal | no | yes | Rhythmic complexity LOW: shortNoteShare is 0.29, within 0.0–0.3 |

## Exercise

```abc
X:1
T:Exercise
L:1/8
Q:1/4=72
M:4/4
K:C
z6 GG | c3 B A2 G2 | c2 d2 e4 | g3 f e2 d2 |
c2 de c4 | c3 B A2 G2 | c2 d2 e4 | g3 f e2 d2 |]
```
