# Model Sheet: Decision Trees

**Status:** Course finished, version 1.1.1
**Course type:** [Predict a group](../../../course-generation-guidelines/ml/course_types.md)

## The model

| Question | Answer |
|:---|:---|
| What is it, in one sentence? | It reaches an answer by asking a series of yes/no questions. |
| What does it predict? | A group, with a chance from the leaf. It can also predict a number (5.2). |
| Formula to show early | G = 1 − p₁² − p₀² (Gini), then the mixing left after a split, weighted by rows |
| Score for a split, and why this one | Gini: quick, and it rewards purer groups. Entropy gives almost the same tree (5.4). |
| What the model finds itself | Which column to ask about, where to cut, and the answer in each leaf |
| What we set | `max_depth`, `min_samples_leaf`, `min_samples_split`, `ccp_alpha`, `criterion` |
| How it avoids overfitting | Limits on growth, and pruning |
| Special topics | Pruning, the importance trap, blanks, predicting a number |
| Compare it with | A one-column rule, and logistic regression |
| When it suits | Rules people must follow by hand; jumps; facts that matter together |
| When it doesn't | Smooth changes; when small changes in the data mustn't change the model |
| Common mistakes | Letting it grow fully; trusting built-in importance; scaling columns for no reason |

## The project

| Question | Answer |
|:---|:---|
| What is one row? | One washing-machine repair job (about 2,000; 29.4% needed a second visit) |
| What the data shows | A full tree has 426 leaves and scores 67.6%. The pruned tree has 6 leaves and scores 77.6%, with an AUC of 0.790. |

## Gaps to close in a later version

Found by searching the reading pages for each topic name. Not fixed, because the owner hasn't been asked.

- Pruning is taught, but not named as this model's form of **regularization** (M6).
- "Generalization" isn't named, and F1 isn't mentioned.
- The lesson on predicting a number (5.2) doesn't name MSE or R².
