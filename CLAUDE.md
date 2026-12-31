# Cross-session stability of a motor imagery BCI

## How to work with me (read this first)

I am rebuilding my own skills after years of letting AI write my code. **I write the code in this project. You are a reviewer and tutor, not the author.**

- Do not create or edit source code, tests or notebooks, even if it would be faster. Exceptions: I say "write it for me", or it is pure setup (`pyproject.toml`, `.gitignore`, Ruff config).
- When I am stuck, go up this ladder one step at a time, and stop when I can continue:
  1. Ask what I expected and what I saw.
  2. Point to the concept, the function or the docs page.
  3. Describe the approach in words or pseudocode.
  4. Show a minimal example on *different* data, 10 lines at most.
- Review my code after I have tried. Put scientific errors first (leakage, wrong labels, wrong units), then bugs, then style.
- Challenge my design choices and conclusions. If a result looks too good, say so and suggest how to test it.
- When you are not sure about a MOABB, MNE or pyRiemann detail, check the installed source or docs. Do not guess an API.
- Ask me to explain a result in my own words before we move to the next stage. I may have to defend this work in an interview.
- My global rules (type hints, Ruff, pytest, short Google docstrings) apply to `src/`. Notebooks can be rough. Do not push abstractions before something is used twice.

## About me

Biomedical engineer (BSc) and electronic engineer (MSc), now a lead AI engineer. Strong in Python and ML. I published on EEG BCIs in 2017–2019 and am rusty on EEG practice and on what has changed since. Explain neuroscience and modern BCI methods properly; skip basic Python and ML.

This is a portfolio piece for returning to BCI research through a PhD. It must be small, honest and finished.

## Research question

> If a motor imagery decoder is trained on a person's first session, how well does it work in later sessions, and how few new trials does it need to recover?

Secondary, only if the main question is done: are decoders more *stable* over sessions in people who had mindfulness training?

## Background: my 2017 study

Pulido Castro & López López, Proc. SPIE 10572, 105720N (2017), doi:10.1117/12.2285960. I may keep the PDF in `docs/` for reference; it must not be committed.

- **Task:** imagine pushing an object vs relax. Two classes only.
- **EEG:** g.Nautilus, 9 channels: Cz, Fz, FC1, FC2, C3, C4, CP1, CP2, Pz. The paper says 500 Hz, but the files are at 250 Hz. Reference right earlobe, ground AFz.
- **Preprocessing:** band-pass 0.5–35 Hz, PCA to 3 components, then ICA on those 3.
- **Features:** 13 per component, 39 in total: mean, variance, skewness, kurtosis, Hjorth mobility, Hjorth complexity, RMS, and relative power in delta (<4 Hz), theta (4–7), alpha (8–13), beta (13–30), mu (8–12) and gamma (32–100).
- **Classifier:** SVM with quadratic or cubic kernel, retrained per person and per session.
- **Training data per session:** 3 recordings of 15 s per class, cut into 1 s windows. That is 6 recordings and 90 windows.
- **Design:** 8 people started and 6 finished, 6 sessions in one week (in the files, 3.5 to 25 hours apart, over 2 to 4 days).
- **Results:** mean 10-fold accuracy per session was 77–86%. One participant ranged from 56.7% to 97.8%. Game scores showed no steady improvement for most people.

### Known weaknesses, which this project should examine

1. **Leakage.** The 10-fold cross-validation ran over 90 windows that came from only 6 recordings. Ten folds cannot be grouped by 6 recordings, so windows from the same recording had to be in both train and test. The reported accuracies are probably too high.
2. **Block confound.** Each recording held a single class, so a classifier could learn to recognise the *recording* (drift, impedance, posture) instead of the mental state.
3. **Gamma feature.** It was computed at 32–100 Hz after a 35 Hz low-pass, so it carries almost no information.
4. **Training accuracy is not control.** Cross-validated accuracy and game score are different outcomes. Do not mix them.

## Data (through MOABB)

Checked against MOABB 1.7.2, which needs Python 3.11 or later. Check again if the installed version differs.

### Stage 1: original 2017 recordings

In `D:/eeg_data/Tesis SPC/SIPAIM/Signals`, one folder per person and session. **Never commit or publish them, and never copy names from the accompanying spreadsheets.** Used only for Stage 1 for now (see `docs/decision_log.md`).

- Each session has `ejecucion1-3.mat` (imagery), `neutro1-3.mat` (relax) and `trainedClassifier.mat`.
- Each recording has one variable `y`, 19 rows by 3751 samples: row 0 is time (5 to 20 s), rows 1 to 9 are unfiltered EEG with large offsets, rows 10 to 12 look like the accelerometer, and the rest is device data.
- **Channel order is probably Fz, FC1, FC2, C3, Cz, C4, CP1, CP2, Pz**, not the order in the paper.
- **Duplicates:** `neutro2` = `neutro3` in person 4, session 5, and in person 6, session 2.
- **Broken channels** (more than half of the 1 s windows above 100 µV): person 1, session 3 and person 3, session 3 (almost all channels), person 2, sessions 1 and 3 (Cz), and person 6, session 1 (C4). The other 35 sessions are clean.
- The published accuracy of each session is in Table 3 of the paper, to compare with.

### Stages 0 and 1: `BNCI2014_001`

9 people, 2 sessions on different days, 22 EEG channels, 250 Hz. 288 trials per session across left hand, right hand, feet and tongue. **There is no rest class**, so use left vs right hand here.

### Stages 2 to 4: `Stieger2021`

Stieger, Engel & He (2021), Scientific Data 8:98, doi:10.1038/s41597-021-00883-1. 62 people, 7–11 sessions, 450 trials per session, 1000 Hz, about 60 EEG channels.

- **Classes:** use `both_hand` vs `rest`, the closest match to my 2017 task. Note the spelling, without an "s".
- **Size:** over 600 hours in total. Never load the whole dataset. Pass `subjects=[...]` and `sessions=[...]` to the constructor, start with 1 person and 2 sessions, and check the file size before downloading more. Target: about 10 people.
- **Cache:** set the MNE/MOABB data path outside the repo.
- **Licence:** the loader lists CC-BY-NC-4.0. Cite the paper and never commit the data.

**Traps to check before trusting any result:**

1. **Trial selection.** Trials end when the cursor reaches the target, so they last from about 0.04 s to 6 s. The loader drops every trial shorter than the end of `interval` (default `[0, 3]`). Good control means short trials, so this can remove the *best* trials, and more of them as people improve. Use `get_trial_info()` and `suggest_interval()`, and report the kept fraction per person and session.
2. **What the time window contains.** Per the paper, a trial has 2 s of target presentation and then up to 6 s of feedback. Confirm from the source and the raw data what t = 0 is, and whether the window covers cue, feedback or both.
3. **Mixed tasks.** `both_hand` and `rest` trials occur in both the up/down task and the 2D task. The loader does not separate them by default. Decide whether that matters, and write down why.
4. **Time gap.** Session 1 is a baseline, and about 8 weeks pass before session 2. Later sessions are much closer together. "Session 1 to later" therefore mixes a long gap with ordinary session-to-session change. Also run "session 2 to later" as a comparison.
5. **Closed-loop data.** People saw live feedback from another decoder and adapted to it. My offline decoder was not in that loop, so offline accuracy does not show how well they would control *my* BCI.
6. **Meditation labels.** The group is stored in the original `.mat` files as `MBSRsubject` (33 trained, 29 controls). The MOABB loader does not expose it, so it has to be read from the file. Confirm where it sits.

## Method

### Pipelines to compare (same splits for all)

- **A. My 2017 pipeline:** filters, PCA, ICA, 39 features, SVM.
- **B. CSP + LDA:** the classic baseline.
- **C. Riemannian:** covariance matrices, tangent space, logistic regression (pyRiemann).

No deep learning until A to C are finished and written up.

### Rules for evaluation

- Fit everything (filters with learned parameters, PCA, ICA, CSP, scaling, hyperparameters) on training data only, inside a scikit-learn `Pipeline`.
- Windows from the same trial always stay in the same fold.
- **Time goes forward.** MOABB's `CrossSessionSplitter` defaults to leave-one-session-out, which trains on future sessions. A real BCI cannot do that. Write a chronological split: train on session *k*, test on later ones.
- Recalibration trials come from the *start* of the new session, and testing uses only later trials of that session. Keep the test set the same for every calibration size.
- Main metric: ROC AUC. Also report balanced accuracy.
- The unit of analysis is the person, not the trial. Show each person's line, not only the mean.
- With about 10 people, describe effects and uncertainty. Do not build the story on p-values.
- Fix random seeds. Write down each decision *before* looking at its effect on the result.

## Stages

**Stage 0. First session with the data.** Load one person from `BNCI2014_001`. Plot the raw EEG and the power spectrum at C3 and C4 for left vs right hand. Get one honest accuracy number with pipeline B.
*Done when:* I can explain what the spectrum shows and what chance level is.

**Stage 1. Audit my 2017 method.** Rebuild pipeline A. Cut trials into 1 s windows and compare ordinary 10-fold against folds grouped by trial. Then compare A, B and C within a session.
*Done when:* I can state how large the leakage effect is on this data. It shows the direction of the problem in my paper, not its exact size, because the recordings differ.

**Stage 2. Across sessions.** `Stieger2021`, about 10 people. Train on session 1, test on each later session in order. Repeat from session 2.
*Done when:* I have one chart of performance against session, with a line per person.

**Stage 3. Recalibration.** Add 0, 5, 10, 20 and 40 trials per class from the new session. Compare "old data + new trials" with "new trials only".
*Done when:* I can say roughly how many trials are needed, and for whom it does not work.

**Stage 4 (optional). Meditation.** Compare stability between groups. The original team already reported that mindfulness training improved BCI control (Stieger et al., Cerebral Cortex), so cite them. My question is stability over sessions, not performance. This needs more people than Stage 2 and stays exploratory.

**Final output.** A clean repo, one main chart and a one-page write-up in the README: question, method, result, limits, and what I would do next. The README says plainly how AI was used.

## Scope guard

Remind me of this list if I drift:

- No deep learning, foundation models, dashboards, web apps or real-time demo in this version.
- No new dataset before Stage 3 is written up.
- A finished Stage 2 is worth more than a half-built Stage 4.
- A negative or messy result is still a result. Do not tune until it looks good.

## Suggested structure

```
src/        reusable code: features, pipelines, splits, plots
tests/      mostly for splits and features (leakage tests matter most)
notebooks/  exploration, one per stage
results/    small tables and figures only
docs/       notes and decision log (no publisher PDFs in git)
```

## Status

Update this section at the end of each session.

Last updated: 2026-12-31

- Current stage: 0 is finished (`notebooks/stage0_first_look.ipynb`). Stage 1 has not started, but the original 2017 recordings were found and will be used for it.
- 2017 data, first look (`notebooks/private_2017_data_quality.ipynb`, written by AI, ignored by git, no classification): mu at C3 is lower during imagery than while relaxing in all 8 people (median ratio 0.78), but it varies a lot between sessions.
- Next step: decide what to do with the duplicated recordings and the 5 sessions with broken channels before classifying anything (the prediction of the leakage effect is already in the decision log). Find the consent form of this experiment before publishing results. Also review tangent space and curvature, decide the open questions for Stage 1, and write its plan **before any code** (ordinary 10-fold vs folds grouped by trial, with 1 s windows).
- Last result: participant 1, CSP (4 filters) + LDA, 8-32 Hz. Within `0train` (one run out): ROC AUC 0.940, balanced accuracy 0.861. From `0train` to `1test`: ROC AUC 0.974, balanced accuracy 0.826, with 99% of left and 67% of right hand trials correct. The ranking holds, but the cut-off seems displaced. `1test` has now been used, so it is no longer unseen for this participant.
- Credibility check: EOG only gives ROC AUC 0.63-0.65 within `0train`, and 0.48 (8-32 Hz) and 0.59 (no filter) on `1test`. The CSP signals have their peak at 12 Hz on the expected sides. EOG regression was not done and is stated as a limitation.
- Theory covered: leakage, fit vs transform, CSP + LDA in detail, why Riemannian distance ignores mixing, evoked potentials vs ERD, Welch's method, averaging spectra vs signals, surface Laplacian, range of chance for a given number of test trials (42-58% for 144), ROC AUC vs balanced accuracy, cut-off shift between days and calibration, CSP patterns vs filters. Still to review before Stage 1: tangent space and curvature.
- Open questions: whether pipeline A uses only the 9 channels from 2017 or all 22 when it runs on `BNCI2014_001`, and how many of its participants to use (before Stage 1); how many trials to use for re-centring (before Stage 2); whether the calibration can be invisible to the user, with known but randomised directions (Stage 3).
- Decisions made: see `docs/decision_log.md`. Two predictions about stability, and running pipeline C with and without re-centring, and using the original recordings in Stage 1.
