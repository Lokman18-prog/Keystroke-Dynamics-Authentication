# Experiment design

This document summarizes the methods used in the USF CAP 4103 team project. The [original implementation](https://github.com/SebastianDelam/BobileMiometrics) is maintained in the team repository.

## Data and split

The KeyRecs recordings contain free-text transcription and fixed-text password entries. The reported experiments use the same cohort of 98 users. Enrollment, validation and test observations are separate portions of session 2. The evaluation does not establish performance on a later recording session.

## Free text

The pipeline summarizes key hold times and intervals between presses. It compares each observation to a median enrollment template and averages the two similarity scores. The team compared enrollment budgets of 50, 100 and 200 observed key events, observation lengths of 10, 20 and 50 events, and two timing scales. Validation EER selected the configuration.

## Fixed text

Each password entry has 10 hold times and 9 press-to-press intervals. The pipeline combines these features, trains PCA on enrollment data and uses 18 components with a Gaussian Naive Bayes classifier per identity. Training examples average three successive entries and overlap. A query summarizes 36 entries by their median.

## Simulated changes of typist

A rolling window combines genuine history with incoming impostor observations. The simulation compares the validation threshold with increases of 0.025, 0.05 and 0.10. It reports missed detections and initially rejected streams alongside conditional delays. Delays are measured in entries or windows, not seconds.

## References

- [Team source code](https://github.com/SebastianDelam/BobileMiometrics) — see `main.py`, `data.py`, `matching.py`, `fixed_text.py`, `performance.py` and `takeovers.py`.
- [KeyRecs dataset](https://doi.org/10.5281/zenodo.7886743)
- [Dataset article](https://doi.org/10.1016/j.dib.2023.109509)
