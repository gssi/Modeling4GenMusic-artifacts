# C2 — Low vision and limited hand span

**Learner.** Giulia plays comfortably up to 72 bpm and reads notes from C4 to G5. She is still learning the dotted-eighth + sixteenth rhythm and has not yet met its reverse (sixteenth + dotted eighth).

**Needs.**

- *Low vision*: The staff must be enlarged at least 1.5 times.
- *Hand span limit*: Her right hand opens comfortably up to a major sixth (9 semitones, 16 cm).

**Teacher's intent.** The teacher asks for an 8-bar exercise in G major, 4/4, at 90 bpm, that practises the dotted-eighth + sixteenth rhythm.

**Expected adaptation.** The tempo is lowered to what Giulia is comfortable with, the rhythm she is learning must appear several times, the rhythm she has not met is kept out, the staff is enlarged and the melody avoids leaps wider than her hand.

## Files

| File | Content |
|---|---|
| `c2.profile.xmi` | learner profile (input) |
| `c2.intent.xmi` | teaching intent (input) |
| `c2.intent.derived.xmi` | derived exercise specification |
| `c2.intent.weaving.xmi` | weaving model (trace of the derivation) |
| `requirements.json` | requirements read from the specification and the weaving |
| `exercise.abc` | the exercise kept (ABC notation) |
| `result.json` | warnings, checks, every attempt, seed and request sent to the model |

## Validation warnings

- `TempoAboveComfort` (warning): The requested tempo (90 bpm) exceeds the comfortable tempo of giulia (72 bpm)

## Requirements

| Id | Requirement | Strength | Origin | Rule | Link |
|---|---|---|---|---|---|
| C2-R1 | The exercise is in the key of G major. | required | teacher | CopyIntent | Refinement |
| C2-R2 | The exercise is in 4/4 time. | required | teacher | CopyIntent | Refinement |
| C2-R3 | The exercise is 8 bars long. | required | teacher | CopyIntent | Refinement |
| C2-R4 | The tempo is not faster than 72 beats per minute. | required | teacher, limited/weighted by the profile | TempoLimit | ConflictFix (90 → 72) |
| C2-R5 | The rhythm dotted eighth note + sixteenth note occurs at least 3 times. | required | teacher, limited/weighted by the profile | StrengthenLearningPattern | Refinement |
| C2-R6 | The rhythm sixteenth note + dotted eighth note never occurs. | required | learner profile | ExcludeNotIntroduced | Derivation |
| C2-R7 | Every note lies between C4 and G5, both included. | required | learner profile | RangeFromLearner | Derivation |
| C2-R8 | The staff is displayed at least 1.5 times its normal size. | required | need (catalog) | ApplyNeeds | Derivation |
| C2-R9 | No two notes played together by the right hand are further apart than 9 semitones (major sixth). | required | need (catalog) | ApplyNeeds | Derivation |
| C2-R10 | No melodic leap between two consecutive notes is wider than 9 semitones (major sixth), so the right hand never has to change position. | required | need (catalog) | ApplyNeeds | Derivation |
| C2-R11 | Rhythmic complexity is medium: “Mix quarter notes with eighth notes”. | preferred | teacher | CopyQualityGoals | Refinement |
| C2-R12 | Melodic complexity is low: “Move mostly by step”. | preferred | quality model | ApplyImplicitGoals | Derivation |

## Generation

- Model: `hf.co/mradermacher/ChatMusician-GGUF:Q4_K_M` via ollama; seed 1444970605.
- Attempts: 2; exercise kept: attempt 2; valid: yes.

Request sent to the model:

```
Human: Using ABC notation, recreate the given text as a musical score.
Meter 4/4
Key G
Note Length 1/8
Tempo 1/4=72
Notes A 8 bar exercise for a beginner piano player. It practises the rhythm c>B, used at least 3 times. It never uses the rhythm c<B. All notes stay between C4 and G5. It is a single melodic line without chords, with no leap wider than 9 semitones. Mix quarter notes with eighth notes. Move mostly by step. </s> Assistant: X:1
T:Exercise
L:1/8
Q:1/4=72
M:4/4
K:G
```

## Checks on the exercise kept

| Check | Blocking | Passed | Message |
|---|---|---|---|
| bars | yes | yes | The exercise has 8 bars, as requested |
| barLength | no | **no** | Bar 8 does not last 4/4 |
| containsPattern | yes | yes | The pattern '8. 16' occurs 4 times (at least 3 required) |
| excludesPattern | yes | yes | The excluded pattern '16 8.' does not occur |
| range | yes | yes | All notes are within the MIDI range 60–79 |
| handSpan | yes | yes | There are no simultaneous notes: the right hand span (9 semitones, major sixth) is respected |
| positionChanges | no | yes | No change of position of the right hand: there are no melodic leaps beyond 9 semitones (major sixth) |
| qualityGoal | no | **no** | Rhythmic complexity MEDIUM: shortNoteShare is 0.84, outside 0.3–0.6 |
| qualityGoal | no | yes | Melodic complexity LOW: meanLeap is 0.13, within 0.0–0.35 |

## Exercise

```abc
X:1
T:Exercise
L:1/8
Q:1/4=72
M:4/4
K:G
(3d^cd e>d d2 B2 | (3cBc d>c c2 A2 | (3BAA (3BAA (3BAA (3BAG | GFGA B2 z2 |
(3d^cd e>d d2 B2 | (3cBc d>c c2 A2 | (3BAA (3BAA (3BAA (3BAG | F/E/D/E/ D4 |]
```
