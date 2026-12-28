# Decision log

Decisions and predictions, written down before seeing the results they affect.

## 2026-12-28: Which pipeline will work best across sessions?

**Status:** prediction made before loading any data. Wording drafted with AI from my own answer.

**Pipelines**

- A: my 2017 method (PCA, ICA, 39 features, SVM)
- B: CSP + LDA
- C: Riemannian (covariance, tangent space, logistic regression)

**Prediction:** when trained on a person's first session, C will have the highest ROC AUC in later sessions.

**Why**

- EEG electrodes are close together and each one picks up a mix of the same sources, so the relationships between channels carry information.
- All three pipelines use those relationships. C keeps the whole covariance matrix of each trial, while A and B reduce it to a few components.
- C also compares covariance matrices with a distance suited to them, instead of the ordinary Euclidean one.

**Weak point:** these are reasons for C to be accurate in general. They do not yet explain why it would stay accurate when the signal changes between sessions.

**Second prediction (low confidence):** A will lose the least ROC AUC from session 1 to later sessions, even if its score is not the highest.

**Why:** PCA and ICA do not use the labels, so A's spatial step is not tuned to the imagery strategy used in session 1. CSP in B is.

**Weak points**

- A's SVM does use the session 1 labels, so a change of strategy can still hurt it.
- PCA and ICA are still fitted on session 1, so a change in cap position or noise can affect them.
- C's spatial step does not use labels either, so this argument separates A from B, but not A from C.

**How to read it:** a small drop only counts as stability if the pipeline is clearly above chance in session 1.

**Result:** pending (Stage 2).


## 2026-12-28: Run pipeline C with and without re-centring

**Status:** decided before loading any data. Wording drafted with AI from a discussion.

**Decision:** in the across-session tests, run two versions of pipeline C:

- **C:** the reference matrix and the classifier both come from the training session.
- **C-rc:** the same classifier, but trials from the new session are centred on the average covariance matrix of that session's first trials. No labels are used.

**Why:** the Riemannian distance ignores channel mixing only when both matrices have the same mixing. With a new cap position, C compares new trials with an old reference. The gap between C and C-rc estimates how much of the drop is a shift that affects both classes equally. What remains after re-centring has other causes, such as a change of strategy.

**Rules**

- The new average uses only trials from the start of the session. Testing uses only later ones.
- All pipelines are tested on the same later trials, including those that do not re-centre.

**Limits**

- C-rc sees unlabelled data from the new session and A, B and C do not, so it is not a like-for-like comparison with A or B.
- If the first trials are unbalanced between classes, the new average leans toward one of them.

**Still to decide, before Stage 2:** how many trials to use for the new average.
