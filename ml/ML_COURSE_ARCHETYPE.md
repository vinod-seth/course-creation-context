# Machine Learning Course Archetype

How to **plan, set up and publish** a course about one machine-learning model. The teaching rules are in [ml_rules.md](../../course-generation-guidelines/ml/ml_rules.md) and the [Core Checklist](../../course-generation-guidelines/generic/07_core_checklist.md); numbers such as A6 or P3 refer to them. Reviews use [ml_tutorial_review_guidelines.md](../../course-review-guidelines/ml/ml_tutorial_review_guidelines.md).

---

## 1. Start with the model's sheet

One page per model, for us and not for students. It's the plan the owner approves before any lesson is written (A6).

| Model | Course type | Sheet | Course |
|:---|:---|:---|:---|
| Linear regression | Predict a number | [sheet](models/linear-regression.md) | Finished |
| Logistic regression | Predict a group | [sheet](models/logistic-regression.md) | Finished |
| Decision tree | Predict a group | [sheet](models/decision-trees.md) | Finished |
| Random forest | Predict a group | [sheet](models/random-forest.md) | **Draft sheet, needs approval** |
| Gradient boosting, nearest neighbours, K-means | | Not started | |

To start a new one, copy [_template.md](models/_template.md). Check [comparisons_used.md](comparisons_used.md) before choosing everyday examples.

Ask the owner about the model, the project and anything the sheet marks as open. The rest have defaults:

| Decision | Default |
|:---|:---|
| Audience | College students with basic Python |
| Dataset | One table we generate, about 2,000 rows, one line to describe a row |
| Planted problems | Blanks, repeats, wrong units, inconsistent spellings, one leaking column |
| Baselines | A lazy guess and a one-column rule |

## 2. The chapters

| Chapter | Lessons | Question it answers |
|:---|:---|:---|
| **1 Meet the model** | 1.1 Meet it · 1.2 The idea on a few rows · 1.3 Scoring, or reading the model | What is it, where is it used, when does it suit, how does it work? |
| **2 Get the data ready** | 2.1 Frame · 2.2 Explore · 2.3 Clean · 2.4 Split · 2.5 Prepare · 2.6 Baseline | How do we build it? |
| **3 Build and improve** | How it works (playground) · how it learns · hyperparameters · fit · measure · validate · improve · diagnose | How good is it, and how do we make it better? |
| **4 Finish** | Cut-off (groups only) · final test · explain · save | How do we use it? |
| **5 Go deeper** (optional) | Four or five special topics. Never opens the test set. | What else should I know? |
| **6 Quiz** | One course quiz of new situations | |

The three finished courses have 25 to 30 pages each, quiz included.

## 3. Files

```
<Course-Name>/                       its own private repository
  metadata.json  README.md  OUTLINE.md  CHANGELOG.md  CREDITS.md  requirements.txt
  data/                              the raw generated table
  reports/originality_report.md      every search and its result
  tutorial/<model>/
    CC-LL-<slug>.mdx                 lesson page
    CC-LL-<slug>.ipynb               lab, generated with its outputs
    CC-LL-<slug>_interview_questions.json
    video/  images/  playgrounds/
  _build/                            the source of everything above
```

**Start from the newest `_build/`**, in the Decision Trees course. Lessons are written in `lessons_c1.py` to `lessons_c6.py`. Generated files are never edited by hand.

| Command | Does |
|:---|:---|
| `python _build/build.py pages` | Writes pages, interview banks, videos and `metadata.json` |
| `python _build/build.py labs <part of a name>` | Runs and writes the matching labs |
| `python _build/check.py <part of a name>` | Runs labs with solutions, and compares every quoted number with the real output |
| `python _build/playground.py --check` | Checks the playground's numbers against the lab's |
| `python _build/originality.py` | Looks for long shared runs of words with other material |

- Labs are slow. Run them in groups by name, for example one group per chapter.
- Changing a hover or a page number can leave a lab out of date. Rebuild the labs that `check.py` names.
- The version comes from the top entry in `CHANGELOG.md`.
- Linear Regression has an older `_build/`: its pages are edited by hand, and its command is `build.py <part of a name>`.

## 4. Order of work

1. Fill in the sheet and compare it with the [topic checklist](../../course-generation-guidelines/ml/topic_checklist.md). **The owner approves it.**
2. Generate the dataset. Check that the planted problems are there, and that the model really does what the sheet promises, such as beating the baselines.
3. Write the outline, and Lessons 1.1 and 1.2. **Show them to the owner.**
4. Create the repository and its card (P2, P3). Then push.
5. Write one chapter at a time: page, lab, interview bank, video. Build the playground with "How it works".
6. Write the quiz last.
7. Work through section I of the Core Checklist, then review against the rubric.
8. Record what the course used in [comparisons_used.md](comparisons_used.md), and update its sheet.

Publishing rules are in section P of the [Core Checklist](../../course-generation-guidelines/generic/07_core_checklist.md). The format of a card is in [COURSE_CREATION_GUIDE.md](../COURSE_CREATION_GUIDE.md).
