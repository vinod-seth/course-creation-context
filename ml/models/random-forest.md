# Model Sheet: Random Forest

**Status:** Project approved on 2026-12-29. The dataset, Chapters 1 to 4 and the playground are written and checked. Chapter 5 and the quiz are next.
**Course type:** [Predict a group](../../../course-generation-guidelines/ml/course_types.md)

## The model

| Question | Answer |
|:---|:---|
| What is it, in one sentence? | It asks many different decision trees and combines their answers. |
| What does it predict? | A group, with a chance. It can also predict a number, by averaging. |
| Formula to show in Lesson 1.1 | p = (p₁ + p₂ + … + p_T) / T, where T is the number of trees and p₁ is the chance given by tree 1 |
| Score for a split, and why this one | Gini inside each tree, defined again here. The forest itself has no loss that it lowers step by step. |
| What the model finds itself | Every tree's questions, cut points and leaf answers |
| What we set | `n_estimators`, `max_features`, `min_samples_leaf`, `max_depth`, `max_samples` |
| How it avoids overfitting | By averaging trees that differ: random rows for each tree, and random columns for each question. More trees make the score steadier. They don't cause overfitting. |
| Special topics | Out-of-bag score; random rows and columns; two kinds of importance; how many trees are enough |
| Compare it with | One pruned tree, and logistic regression |
| When it suits | Tables with mixed columns, many weak clues, and little time for tuning |
| When it doesn't | A rule people must follow by hand; answers outside the range seen in training; a very small or very fast model |
| Common mistakes | Tuning the number of trees like the other settings; trusting built-in importance; expecting it to always beat a simple model |

## The project

| Question | Answer |
|:---|:---|
| What is one row? | One second-hand item listed for sale online. **Did it sell within a week?** |
| What must be true of the data? | **Many weak clues, and none strong alone**, so one tree changes a lot and a forest really wins. Checked on training rows: no column alone passes an AUC of 0.67, and the forest (0.841) beats one tree (0.727) and logistic regression (0.763) in all 15 checks. |
| Columns | Price against similar items, number of photos, length of the description, condition, age of the item, seller's past sales, reply time, distance to the town centre, delivery, day listed, type of item |
| Leaking columns | Payment method, which is filled in only after a sale, and first-week views, which are known too late |
| Cost of each mistake | A pickup van booked for nothing (₹40), against a rush pickup (₹100). We dropped the first idea, a paid boost, because a boost would itself change whether the item sells. |

It must not repeat Module 6 of *Data Science & GenAI*, which builds a forest on loan applications.

## Topics

| Topic | Plan |
|:---|:---|
| Scaling | Not needed for trees. One short check shows it. |
| Learning rate, epochs, convergence, early stopping | Left out. A forest doesn't learn in rounds. One line says so, and points ahead to boosting. |
| Out-of-bag score | Its own lesson, beside "Validate". It's compared with cross-validation. |
| Random rows and random columns | One lesson each, so neither grows too long |
| How many trees are enough? | Its own lesson, with a chart that flattens out |
| Pruning | Left out. One line says why the trees are left deep, and links to Decision Trees. |
| Go deeper | Two kinds of importance · predicting a number · blanks · extra-random trees · what boosting does differently |

**Playground idea:** ten small trees vote on one item. The learner adds trees, and turns random rows and random columns on and off.

## Everyday examples

Module 6 already uses bus passengers for this idea, and Lesson 5.5 of Decision Trees uses a jumpy luggage scale. Asking friends about a restaurant and getting a second doctor's opinion are widely used elsewhere, so avoid them too.

| For | Comparison | Searched? |
|:---|:---|:---|
| Meet the forest | Neighbours guessing when the power will come back, each knowing a different part of the street | Yes, no match |
| Random rows | Each cook tests a recipe with a different handful from the same sack of rice | Yes, no match |
| Random columns | Reading the same room from different windows | Yes, no match |
| Out-of-bag | A question checked only by people who haven't seen its answer | Yes, no match |

## Decisions

- **Project:** second-hand items, approved. The full plan is the course's `OUTLINE.md`.
- **Students don't need Decision Trees first.** Lesson 1.2 explains a tree in one short section, and links to that course.
