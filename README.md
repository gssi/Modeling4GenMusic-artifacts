# Model-driven generation of music exercises for learners with special needs — artifacts

This repository accompanies the paper *Model-Driven Generation of Music Exercises for Learners with Special Needs*
(under review). It contains the artifacts that the paper describes but does not report in full:
the metamodels, the validation and transformation scripts, the models and results of the
experiment, and the questionnaire of the expert study.

> The repository is anonymised for double-blind review. The source code of the tool that runs
> these scripts (editor, backend, generation) will be linked after the review.

## Demo and expert pages

Two static sites are published on GitHub Pages from this repository
(`.github/workflows/pages.yml`); neither needs a backend.

- **Demo of the studio** ([`dist-demo/`](dist-demo/), at the root of the site: \<demo URL\>). A
  snapshot of the modelling studio: the metamodels, the models of the five cases, the validation
  and derivation rules, the derived specifications with their weaving models and the generated
  exercises of the published run are read from `snapshot.json`.
- **Case pages for the expert study** ([`dist-experts/`](dist-experts/), at `experts/`:
  \<demo URL\>/experts/). The material given to the experts: for each case, the description of
  the learner and of the intent, the requirements with their identifiers, the score with playback
  (enlarged for C2 and C4) and the files to download. Automatic checks are hidden, so that experts
  judge the notes and not the tool's verdict. Adding `?view=full` to the address, before the `#`,
  shows the researcher view (checks, all attempts, request sent to the model, rule behind each
  requirement); the expert view has no link to it.

Playback downloads the instrument sounds from the Internet.

## Contents

| Folder | What it contains | Paper |
|---|---|---|
| [`metamodels/`](metamodels/README.md) | the five metamodels (`profile`, `needs`, `exercise`, `quality`, `weaving`) in Ecore and Emfatic, with diagrams | Sec. 4, Sec. 5.3 |
| [`epsilon/`](epsilon/README.md) | the EVL validation scripts and the ETL derivation (`derive.etl`), with the catalog of their rules | Sec. 5 |
| [`experiment/`](experiment/README.md) | the five cases C1–C5: input models, derived specifications, weaving models, requirements, generated exercises, checks | Sec. 8 |
| [`questionnaire/`](questionnaire/README.md) | the questionnaire for the expert study (RQ3) and the printable answer sheet | Sec. 8, Appendix |
| [`dist-demo/`](dist-demo/) | static snapshot of the tool (see above) | Sec. 7 |
| [`dist-experts/`](dist-experts/) | case pages for the expert study (see above) | Sec. 8 |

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
