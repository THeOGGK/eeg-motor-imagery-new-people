# Does a brain-signal model work on new people? (EEG motor imagery, v2)

**Question:** Which changes help a left-vs-right fist imagery classifier work on people it has never seen?

**Data:** PhysioNet EEG Motor Movement/Imagery dataset, 105 people (4 skipped for a different file format), imagined left/right fist, 64 channels, 160 Hz.

**Method:** band-pass 8 to 30 Hz, epochs 0.5 to 3.5 s after the cue. Every score is on people the model never trained on (5 folds split by person). Features/models: CSP + LDA/logistic regression, Riemannian tangent space + logistic regression, filter-bank CSP, and EEGNet (PyTorch). Scores are averaged over people, with the standard error of the mean (SEM).

| Experiment | Accuracy on new people |
|---|---|
| Version 1 repeat (10 people, 64 ch) | 52.4% +/- 2.0 |
| All people, 64 ch | 60.2% +/- 1.2 |
| All people, motor channels only | 58.9% +/- 1.1 |
| Motor ch, no calibration (logistic) | 59.3% +/- 1.1 |
| + 10 / 20 / 40 calibration trials | 61.5% / 61.3% / 61.0% (+/- 1.2 / 1.5 / 2.4) |
| EEGNet (one random start) | 62.5% +/- 1.3 |
| Tangent space + logistic (motor ch) | 62.6% +/- 1.3 |
| Filter-bank CSP + logistic (motor ch) | 60.4% +/- 1.2 |
| EEGNet, 3 random starts averaged | 64.8% +/- 1.3 |
| Ensemble: EEGNet x3 + tangent space + FBCSP | 64.0% +/- 1.4 |
| Chance | 50% |

![Results](results_v2.png)

**Findings:** The biggest gain came from training on more people: going from 10 to 105 people raised accuracy on new people from 52.4% to 60.2% (about +8 points). Among model changes, averaging EEGNet over 3 random starts beat a single start by 2.3 +/- 0.6 points (paired across the same 105 people), reaching 64.8%, which is about 11 standard errors above chance. Several ideas did not clearly help: using only motor-cortex channels (58.9% vs 60.2%), filter-bank CSP (60.4%), and an equal-weight ensemble (64.0%, no better than EEGNet alone). A simple tangent-space model (62.6%) matched a single EEGNet, so a bigger model is not automatically better. Even the best result is modest, so I treat this as a baseline. Next I would tune EEGNet on a separate validation split, test on a second dataset, and try adapting the model with a few trials from each new person.

**Limits:** one dataset, imagined movement only, healthy volunteers, EEG is noisy, no hyperparameter tuning, one 5-fold split, and I compared about 12 methods on the same test people, so the best number is probably slightly optimistic.

**Credits:** I wrote and ran this as a learning project with help from Claude (an AI assistant) for code and for drafting this write-up; I checked the numbers against the notebook output, plus MNE, scikit-learn, pyRiemann, PyTorch, EEGNet (Lawhern et al., 2018), PhysioNet (Schalk et al., 2004).
