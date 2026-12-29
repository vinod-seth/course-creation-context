# Model Sheet: Logistic Regression

**Status:** Course finished, version 1.2.0
**Course type:** [Predict a group](../../../course-generation-guidelines/ml/course_types.md)

## The model

| Question | Answer |
|:---|:---|
| What is it, in one sentence? | It predicts the chance of a yes, by adding up the facts and squeezing the total to between 0 and 1. |
| What does it predict? | A chance, which becomes yes or no after we choose a cut-off |
| Formula to show in Lesson 1.1 | z = b + w₁x₁ + …, then y′ = 1 / (1 + e⁻ᶻ) |
| Loss, and why this one | Log loss. Being sure and wrong costs far more than being unsure. |
| What the model finds itself | The bias b and the weights w |
| What we set | Learning rate, batch size, epochs, and C for the strength of regularization |
| How it avoids overfitting | Regularization (L2 and L1) and early stopping |
| Special topics | Odds, honest chances, cut-off, rare yes, more than two groups |
| Compare it with | A one-column rule |
| When it suits | A yes/no answer, where the chance itself is useful and must be explained |
| When it doesn't | Sharp jumps, or facts that only matter together |
| Common mistakes | Always using 0.5 as the cut-off; judging by accuracy alone; reading C backwards, as a small C means **stronger** regularization |

## The project

| Question | Answer |
|:---|:---|
| What is one row? | One clinic appointment (about 2,000; 22.8% missed) |
| Cost of each mistake | A phone call that wasn't needed, against an empty slot |
| Final test | AUC 0.755. Saves ₹15.70 per visit at a 20% cut-off. |

## Gaps to close in a later version

Found by searching the reading pages for each topic name. Not fixed, because the owner hasn't been asked.

- "Underfitting", "generalization" and "convergence" aren't named (M6).
- F1 isn't mentioned.
- Unusual values ("outliers") aren't named.
