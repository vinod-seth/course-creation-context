# ML Tutorial Archetype

How to **plan, set up and publish** a machine-learning tutorial. The teaching rules are in the [ML Tutorial Checklist](../course-generation-guidelines/generic/07_ml_tutorial_checklist.md); numbers such as A4 or H1 refer to it. The review rubric is in [ml_tutorial_review_guidelines.md](../course-review-guidelines/ml_tutorial_review_guidelines.md).

**Use it when** a course or module teaches a model (linear regression, random forest, boosting, a neural network) to beginners. For candidate-specific interview preparation, use [RESUME_TO_OFFER_ARCHETYPE.md](RESUME_TO_OFFER_ARCHETYPE.md).

---

## 1. Decide these first

| Decision | Default |
|:---|:---|
| Audience | College students with basic Python |
| Model | One model per module |
| Dataset | One generated or openly licensed table, described in one line |
| Target | A number or a group, because that decides the scores and baselines |
| Planted problems | Blanks, repeats, wrong units, inconsistent spellings, one leaking column |
| Baselines | A lazy guess and a one-column rule |

Ask the course owner only about the model and the dataset. The rest have defaults.

## 2. Module skeleton

| Lesson | Topic | Question it answers |
|:---|:---|:---|
| N.0a | Meet \<the model\> | 1 What is it? 2 Where is it used? 3 When does it suit? |
| N.0b | The idea on five rows | 4 How does it work? |
| N.1–N.6 | Frame · Explore · Clean · Split · Prepare · Baseline | 5 How do we build it? |
| N.7–N.8 | How it works on real data (playground) · Fit | 5 |
| N.9–N.10 | Measure · Validate | 6 How good is it? |
| N.11–N.12 | Improve or tune · Diagnose | 7 How do we make it better? |
| N.13–N.15 | Final test · Explain · Save | 8 How do we use it? |
| N.16 | Module quiz | |

## 3. Files for each lesson

```
tutorial/<NN_module>/
  NN-SS-<slug>.mdx                        lesson page
  NN-SS-<slug>.ipynb                      lab, generated with its outputs
  NN-SS-<slug>_interview_questions.json   interview bank
  video/NN-SS-<slug>.video.md             video script, generated
  images/  playgrounds/  README.md  VIDEO_GUIDE.md
_build/
  mN_datasets.py   mN_content.py   mN_openings.py   mN_interview.py   mN_video.py
  build_moduleN.py   check_moduleN.py
```

- Generate labs and scripts from `_build/`. Never edit the generated files by hand.
- `mN_openings.py` holds every lesson's opening and Next line, and writes them into the page, lab and video (C8).
- The check script must fail if a page drifts from its opening, or a quoted number from its output.

## 4. Register the lessons

- Add each lesson to `metadata.json` with all three modes: `mdx`, `notebook` and `interview` (H1). A quiz has only `mdx`.
- Update `version` and `lessons` in the same change.
- A new course also needs a catalogue entry. See [COURSE_CREATION_GUIDE.md](COURSE_CREATION_GUIDE.md).

## 5. Host and publish

| Fact | Why it matters |
|:---|:---|
| Course repositories and the catalogue live in the **`courseflow-content`** organisation | The portal can't read other owners' private repositories, and hides the course |
| The portal reads the branch named in the catalogue entry, normally `main` | Work on another branch looks missing |
| Browsers keep course files for 10 minutes, and an open tab keeps its lesson list | After a push, wait 10 minutes and refresh, or use a private window |
| Pushing course content doesn't update playgrounds shown in the portal | Those are part of the portal's code, and need their own portal deployment |

Ask before pushing. Afterwards, confirm the new version is on GitHub, then ask the owner to check it in the portal.

## 6. Order of work

1. Read the checklist (A1) and settle section 1.
2. Build the dataset, and check that its planted problems are there.
3. Write the two opening lessons, and show them to the owner before building the rest.
4. Build the steps in order: page, lab, interview bank, video.
5. Build the playground alongside N.7.
6. Write the quiz last.
7. Work through section I of the checklist, then review against the rubric.
