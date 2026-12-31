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


## 2026-12-31: Use the original 2017 recordings in Stage 1

**Status:** decided after checking the format and quality of the files, but before classifying anything. Wording drafted with AI from a discussion.

**Decision:** Stage 1 audits the 2017 method on the original recordings, which were found on an old hard drive. This is an exception to the rule of not adding datasets before Stage 3, because it answers the Stage 1 question better: the size of the leakage can be measured on the data of the paper, not only its direction on other data.

**What the files show**

- 240 recordings of 15 s, 6 per session. Six people have 6 sessions, one has 3 and one has 1, as in the paper.
- The task was imagined movement ("ejecucion") vs relaxing ("neutro"), according to the paper, the conference slides and my own memory.
- **Sampling rate:** the files are at 250 Hz. The paper says 500 Hz, but my article about an earlier experiment with the same headset says 250 Hz.
- **Time between sessions:** 3.5 to 25 hours, with a median of about 5. The cap was removed between sessions.
- **Order:** the two classes alternate in almost all sessions.
- **Duplicates:** `neutro2` and `neutro3` are identical in person 4, session 5, and in person 6, session 2.
- **Channel order:** the order listed in the paper (Cz, Fz, FC1, FC2, C3, C4, CP1, CP2, Pz) does not fit the similarity between signals. The order Fz, FC1, FC2, C3, Cz, C4, CP1, CP2, Pz fits much better, in 36 of 40 sessions. Left and right cannot be told apart with this check, so that part relies on the usual convention.

**Rules**

- The recordings stay outside the repo and are not published. The consent form for this experiment has not been found yet. The one from October 2016 belongs to my thesis experiment, which is a different study.
- They are only used for Stage 1 for now. The data of the thesis experiment is not used in this project.

**Still to decide, before running anything:** what to do with the duplicated recordings.


## 2026-12-31: How large is the leakage in my 2017 study?

**Status:** prediction made before classifying any of the recordings. Wording drafted with AI from my own answer.

**Prediction:** the mean accuracy, 77-86% in the paper, will drop to about 70% when no recording is in both train and test.

**Why:** part of the published accuracy comes from windows of the same recording being in train and test. However, the participants could control the game and pass through some of the hoops, so the system must have detected some motor imagery.

**Weak points**

- The study did not measure how many hoops a random or fixed control would get, so the score of the game (3.3 of 10 on average) cannot be compared with chance.
- Even if the control was real, it could come from something other than imagery, such as muscle activity or blinks.

**Result:** pending (Stage 1).
