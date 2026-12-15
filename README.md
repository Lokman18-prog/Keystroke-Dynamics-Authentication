# Keystroke Dynamics Authentication

**Python · NumPy · scikit-learn · Matplotlib**

A USF Mobile Biometrics team project exploring how typing rhythms can help verify a user's identity. The experiments compare free-text transcription with fixed-text password entry and simulate changes of typist during a session.

[Team source code and original project](https://github.com/SebastianDelam/BobileMiometrics)

## Project guide

- [Experiment design](docs/EXPERIMENTS.md) — data, models and simulated changes of typist.
- [Results](docs/RESULTS.md) — validation and test metrics, figures and limitations.
- [Credits and sources](CREDITS.md) — team contributions and dataset attribution.

## My contribution

I worked on the Python implementation as part of the CAP 4103 Mobile Biometrics team at the University of South Florida in Fall 2026. The team repository also includes work and figures added by my teammates.

## Results at a glance

The recorded experiments used the same cohort of 98 users in both modes.

| Mode | Test EER | Observation size |
| --- | ---: | --- |
| Free text | 21.96% | 20 observed key events |
| Fixed text | 5.30% | 360 observed key events |

The modes use different features, models and observation lengths. These exploratory results come from a within-session split. The fixed-text test result did not meet the initial target of below 5% EER. Session takeovers were simulated.

![DET curve for fixed text from the team repository](https://raw.githubusercontent.com/SebastianDelam/BobileMiometrics/main/results/det_fixed.png)

*Figure from the team repository.*

## Source code map

The implementation lives in the [team repository](https://github.com/SebastianDelam/BobileMiometrics).

| File | Purpose |
| --- | --- |
| [main.py](https://github.com/SebastianDelam/BobileMiometrics/blob/main/main.py) | Runs the experiments and saves outputs |
| [data.py](https://github.com/SebastianDelam/BobileMiometrics/blob/main/data.py) | Loads free-text windows and writes tables |
| [matching.py](https://github.com/SebastianDelam/BobileMiometrics/blob/main/matching.py) | Builds free-text features and matching scores |
| [fixed_text.py](https://github.com/SebastianDelam/BobileMiometrics/blob/main/fixed_text.py) | Loads fixed-text features and trains models |
| [performance.py](https://github.com/SebastianDelam/BobileMiometrics/blob/main/performance.py) | Computes metrics and plots curves |
| [takeovers.py](https://github.com/SebastianDelam/BobileMiometrics/blob/main/takeovers.py) | Simulates changes of typist |

## Run the team project

Open a terminal in a local copy of the team repository with Python 3 installed. The data directory must contain `free-text.csv` and `fixed-text.csv`.

```bash
python -m pip install -r requirements.txt
python main.py --data-dir . --output-dir results_local
```

See the [KeyRecs dataset record](https://doi.org/10.5281/zenodo.7886743) for data and attribution.
