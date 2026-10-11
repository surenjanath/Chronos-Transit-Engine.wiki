# The trained model

The model the engine was measured with ships with the repository, in the
[`models/`](https://github.com/surenjanath/Chronos-Transit-Engine/tree/main/models) folder (27 MB). You do not
need to download data or train anything to use it.

## Using it

```bash
git clone https://github.com/surenjanath/Chronos-Transit-Engine.git
cd Chronos-Transit-Engine
./run.sh
```

On first start `run.sh` copies the model into `data/models/`, where the engine looks for it. To do that by hand:

```bash
mkdir -p data/models && cp models/* data/models/
```

## What is in the folder

| File | What it is |
|---|---|
| `cte_cnn.pt` | The five neural networks |
| `stacker.joblib` | The second stage: boosted trees on the networks' output and 57 measurements |
| `signalcheck.joblib` | The parameters-only model behind the [[Signal Check]] page |
| `metrics.json` | Scores on the 1,515 held-out stars, with the prediction for each star |
| `signalcheck.json` | The Signal check model's scores |
| `history.json` | The training run that produced the networks |

## What it can do

| On 1,515 Kepler stars it never saw | |
|---|---|
| AUC, planet against the rest | 0.997 |
| NASA-confirmed planets called planets | 330 of 331 |
| Other signals kept out of the vetting queue | 1,087 of 1,094 |

See [[Results]] for the rest, and [[The Classifier]] for how it works.

## What to know before relying on it

- **Kepler only.** It was trained and measured on Kepler long-cadence data. It runs on TESS and K2 light curves,
  but its accuracy there has not been measured.
- **Versions.** The `.joblib` files are Python pickles made with scikit-learn 1.9.1. A different scikit-learn may
  refuse to load them or warn. Install the same version, or retrain.
- **Pickles run code when loaded.** Load these files only from this repository or another source you trust.
- **A probability is not a confirmation.**

## Building on it

- **More data.** `python manage.py build_kepler_dataset --per-class N` downloads more labelled Kepler stars from
  NASA. The model here used 7,496 of the roughly 8,500 available.
- **Retrain.** `python manage.py train_model`, then `python manage.py train_signal_check`. A new model replaces the
  current one only if it meets the acceptance floor.
- **Check your changes.** `python manage.py verify`, `python manage.py benchmark`, and
  `python manage.py variable_study` measure the same things reported in the paper, so you can tell whether a
  change helped.
- **Look for something new.** `python manage.py survey` runs the engine over every star on disk and lists the
  signals no NASA table contains. See [[Where the Engine and NASA Disagree]].

## Licence

MIT, for the code and the model: use it, change it, build on it, keep the copyright notice.
