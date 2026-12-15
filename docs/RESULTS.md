# Experimental results

The [team summary](https://github.com/SebastianDelam/BobileMiometrics/blob/main/results/summary.csv) reports the selected settings for 98 users. EER is the point where false acceptance and false rejection rates are approximately equal. Lower is better.

| Mode | Validation EER | Test EER | Observation size |
| --- | ---: | ---: | --- |
| Free text | 22.87% | 21.96% | 20 observed key events |
| Fixed text | 4.07% | 5.30% | 360 observed key events |

The two modes differ in features, models and observation sizes. Their performance difference cannot be attributed to text type alone. The fixed-text test result missed the initial target of below 5% EER. The methods were explored on portions of the same recording, so an independent session is needed for confirmation.

## Figures and tables

- [ROC curve, free text](https://github.com/SebastianDelam/BobileMiometrics/blob/main/results/roc_free.png)
- [DET curve, fixed text](https://github.com/SebastianDelam/BobileMiometrics/blob/main/results/det_fixed.png)
- [All recorded results](https://github.com/SebastianDelam/BobileMiometrics/tree/main/results)
- [Simulated takeover outcomes](https://github.com/SebastianDelam/BobileMiometrics/blob/main/results/rq3_takeovers.csv)

Takeover experiments simulate a change of typist. Report missed detections and initially rejected streams alongside delays. The delay units are password entries or free-text windows.
