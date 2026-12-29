# Model Sheet: Linear Regression

**Status:** Course finished, version 1.2.1
**Course type:** [Predict a number](../../../course-generation-guidelines/ml/course_types.md)

## The model

| Question | Answer |
|:---|:---|
| What is it, in one sentence? | It predicts a number by starting from a fixed amount and adding something for each fact it knows. |
| What does it predict? | A number |
| Formula to show in Lesson 1.1 | y′ = b + w₁x₁, then more facts: y′ = b + w₁x₁ + w₂x₂ |
| Loss, and why this one | Mean squared error. Big misses count far more, and it leads to one best line. |
| What the model finds itself | The bias b and the weights w |
| What we set | Learning rate, batch size, epochs, and alpha for ridge and lasso |
| How it avoids overfitting | Few columns, and regularization: L2 (ridge) and L1 (lasso) |
| Special topics | Log of the price, combined effects, assumptions, the statistics report |
| Compare it with | A one-column rule; a curve |
| When it suits | The answer rises or falls fairly steadily with each fact, and must be explained |
| When it doesn't | Sharp jumps, or facts that only matter together |
| Common mistakes | Reading a weight as a cause; comparing weights of unscaled columns; trusting answers far outside the data |

## The project

| Question | Answer |
|:---|:---|
| What is one row? | One used car that was sold (about 2,000) |
| What the data shows | Prices fall quickly and then slowly, so the log of the price wins |
| Final test | Average miss 0.479 lakh, R² 0.913, against 0.872 and 0.812 for the plain line |

## Gaps to close in a later version

Found by searching the reading pages for each topic name. Not fixed, because the owner hasn't been asked.

- The loss is explained in words and a table. It has no formula with symbols (M3).
- "Underfitting", "generalization" and "convergence" aren't named (M6).
- Early stopping isn't mentioned (M7).
- There is no originality report, so we can't show what was searched (O2). Search its comparisons and write one.
