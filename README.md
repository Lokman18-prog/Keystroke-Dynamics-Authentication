# Keystroke Dynamics Authentication

**Python · NumPy · scikit-learn · Matplotlib**

A USF Mobile Biometrics team project exploring how typing rhythms can help verify a user's identity. The experiments compare free-text transcription with fixed-text password entry and simulate changes of typist during a session.

## My contribution

I worked on the Python implementation as part of the CAP 4103 Mobile Biometrics team at the University of South Florida in Fall 2026. See [team credits](CREDITS.md) for all contributors and the original repository.

## Project structure

| File | Purpose |
| --- | --- |
| [main.py](main.py) | Runs the three research questions and saves results. |
| [data.py](data.py) | Loads free-text windows and writes tables. |
| [matching.py](matching.py) | Builds free-text features and matching scores. |
| [fixed_text.py](fixed_text.py) | Loads fixed-text features and trains PCA/Naive Bayes models. |
| [performance.py](performance.py) | Computes evaluation metrics and plots curves. |
| [takeovers.py](takeovers.py) | Simulates changes of typist. |
| [make_figures.py](make_figures.py) | Generates additional figures. Originally named RQ1_Code in the team repository. |
| [requirements.txt](requirements.txt) | Lists Python dependencies. |

## Run locally

Install Python 3 and open a terminal in this repository. Obtain the KeyRecs dataset from the [official record](https://doi.org/10.5281/zenodo.7886743). The data files are not included here. Place free-text.csv and fixed-text.csv in a data directory, then run:

```powershell
python -m pip install -r requirements.txt
python main.py --data-dir "path/to/data" --output-dir results_local
python make_figures.py --data-dir "path/to/data" --output-dir results_local
```

## Results at a glance

The recorded experiments used 98 users in both modes. Test EER was 21.96% for free text and 5.30% for fixed text. The modes used different features, models and observation lengths. These exploratory within-session results do not establish generalization to another session. Takeovers were simulated.

- [Experiment design](docs/EXPERIMENTS.md)
- [Results and limitations](docs/RESULTS.md)
- [Team code and original results](https://github.com/SebastianDelam/BobileMiometrics)
- [Team credits and dataset attribution](CREDITS.md)
