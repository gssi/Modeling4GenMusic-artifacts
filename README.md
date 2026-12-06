# Model-driven generation of music exercises for learners with special needs — artifacts

This repository accompanies the paper *Model-Driven Generation of Music Exercises for Learners with Special Needs*
(under review). It contains the artifacts that the paper describes but does not report in full:
the metamodels, the validation and transformation scripts, the models and results of the
experiment, and the questionnaire of the expert study.

> The repository is anonymised for double-blind review. The source code of the tool that runs
> these scripts (editor, backend, generation) will be linked after the review.

## Contents

| Folder | What it contains | Paper |
|---|---|---|
| [`metamodels/`](metamodels/README.md) | the five metamodels (`profile`, `needs`, `exercise`, `quality`, `weaving`) in Ecore and Emfatic, with diagrams | Sec. 4, Sec. 5.3 |
| [`epsilon/`](epsilon/README.md) | the EVL validation scripts and the ETL derivation (`derive.etl`), with the catalog of their rules | Sec. 5 |
| [`experiment/`](experiment/README.md) | the five cases C1–C5: input models, derived specifications, weaving models, requirements, generated exercises, checks | Sec. 8 |
| [`questionnaire/`](questionnaire/README.md) | the questionnaire for the expert study (RQ3) and the printable answer sheet | Sec. 8, Appendix |

## The approach in one paragraph

A teacher describes a *teaching intent* (key, meter, bars, tempo, patterns to practise, quality
goals) for a learner described by a *learner profile* (comfortable tempo, range, skills, pattern
mastery, functional needs). Needs are typed by a *need catalog* and quality goals by a *quality
model*, both written once by experts. EVL scripts check the inputs; an ETL transformation derives
a complete *exercise specification* and a *weaving model* that links each of its elements to the
elements of the inputs it comes from. The specification is turned into a request for a music
language model (ChatMusician) and into the criteria used to accept its output; the weaving model
is turned into a plain-language reason for each requirement.

## Notes

- Thresholds and need types are a modelling proposal: they describe functional limits, not
  diagnoses, and are not clinically validated.
