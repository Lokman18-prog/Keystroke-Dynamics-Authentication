# Keystroke Dynamics Authentication

**Python · NumPy · scikit-learn · Matplotlib**

A USF Mobile Biometrics team project exploring how typing rhythms can help verify a user's identity. The experiments compare free-text transcription with fixed-text password entry and simulate changes of typist during a session.

[Explore the team repository and source code](https://github.com/SebastianDelam/BobileMiometrics) · [View recorded results](https://github.com/SebastianDelam/BobileMiometrics/tree/main/results)

## My contribution

I worked on the Python implementation as part of the CAP 4103 Mobile Biometrics team at the University of South Florida in Fall 2026. The team repository also includes work and figures added by my teammates.

## How it works

- **Free text** — Summarize key hold times and intervals between presses, then compare observations with a user's enrollment template.
- **Fixed text** — Combine 19 timing features, apply principal component analysis (PCA), and train a Gaussian Naive Bayes classifier for each claimed identity.
- **Evaluation** — Compare enrollment budgets and observation lengths using equal error rate (EER), ROC and DET curves.
- **Session simulation** — Test how acceptance thresholds affect detection when an impostor replaces the original typist.

## Results

The recorded experiments used the same cohort of 98 users in both modes.

| Mode | Test EER | Observation size |
| --- | ---: | ---: |
| Free text | 21.96% | 20 observed key events |
| Fixed text | 5.30% | 360 observed key events |

The modes use different features, models and observation lengths. These results are exploratory and come from a within-session split. The fixed-text test result did not meet the initial target of below 5% EER. Session takeovers were simulated.

![DET curve for fixed text from the team repository](https://raw.githubusercontent.com/SebastianDelam/BobileMiometrics/main/results/det_fixed.png)

*Figure from the team repository. See the [full results](https://github.com/SebastianDelam/BobileMiometrics/tree/main/results) for additional plots and tables.*

## Run the team project

The source code and `requirements.txt` are available in the [team repository](https://github.com/SebastianDelam/BobileMiometrics). With Python 3 installed, open a terminal in a local copy of that repository and run

```bash
python -m pip install -r requirements.txt
python main.py --data-dir . --output-dir results_local
```

The data directory must contain `free-text.csv` and `fixed-text.csv`. Obtain the files and review their terms at the [KeyRecs dataset record](https://zenodo.org/records/7886743). The command writes new output to `results_local`.

## Credits and data

Developed as a group project for CAP 4103 at USF. The [team repository](https://github.com/SebastianDelam/BobileMiometrics) lists its contributors and contains the implementation and figures. Dataset details and attribution are available through the [KeyRecs DOI](https://doi.org/10.5281/zenodo.7886743) and the [dataset article](https://doi.org/10.1016/j.dib.2023.109509).
