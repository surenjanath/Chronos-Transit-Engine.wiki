# Running it

## Install and start

Python 3.11 or newer.

```bash
git clone https://github.com/surenjanath/Chronos-Transit-Engine.git
cd Chronos-Transit-Engine
./run.sh            # http://127.0.0.1:8765
```

The first start creates a virtual environment, sets up the database, and installs the trained model that ships
with the repository ([[The Trained Model]]). Nothing has to be downloaded or trained first.

## Pages

| Page | What it is for |
|---|---|
| Overview | What has been run, what is waiting |
| New analysis | Start a run: MAST target, CSV upload or simulated star |
| Runs / Targets | Every run and every star, with filters |
| Run page | Parameters, flags, probabilities, plots, further signals, the audit trail |
| Vetting | The queue of confident planet candidates, to confirm or reject by hand |
| Signal check | A verdict from numbers alone ([[Signal Check]]) |
| Calculator | Planet size, orbit and temperature from a depth and a star |
| Benchmark | Blind runs on held-out stars, scored against the labels |
| Validation | Acceptance checks, the model's scores, training history |
| Atlas / Map | Detections among known planets; a to-scale map of planetary systems |
| Automation | Scheduled cycles: new TESS candidates, more data, retraining |
| Audit log | Every record written by every run |
| Settings | Pipeline parameters |

## Commands

```bash
python manage.py seed                    # demonstration runs
python manage.py build_kepler_dataset    # labelled Kepler data from MAST (--per-class N, --workers N)
python manage.py train_model             # train and score the classifier
python manage.py train_signal_check      # train the parameters-only model
python manage.py benchmark               # blind runs on held-out stars (--per-class N)
python manage.py injection_study         # injection and recovery (--trials N)
python manage.py verify                  # acceptance checks
python manage.py autopilot               # one automation cycle (--loop to continue)
python manage.py survey                  # blind runs on every star on disk; lists signals NASA does not have
python manage.py variable_study          # planets injected into variable stars (--seed N, --no-injection)
python -m pytest                         # tests
```

## Settings

| Variable | Default | Purpose |
|---|---|---|
| `CTE_DATABASE_URL` | SQLite in `data/` | A PostgreSQL URL to archive there instead |
| `CTE_DATA_DIR` | `./data` | Database, logs, archives, models, downloaded photometry |
| `CTE_PORT` | `8765` | Port used by `run.sh` |
| `CTE_MAX_WORKERS` | `2` | Runs at once |
| `CTE_BLS_WORKERS` | cores − 2, at most 8 | Processes for the period search |
| `CTE_DEBUG` | `1` | Set `0` outside local use, with `DJANGO_SECRET_KEY` and `CTE_ALLOWED_HOSTS` |

Pipeline defaults, changeable on the Settings page:

| Setting | Default |
|---|---|
| Sigma clip | 5σ, window 101 samples |
| Detrend | third order, 1.5 days |
| Period range | 0.5 to 30 days |
| Transit length | 1% to 10% of the orbit |
| Detection threshold (SDE) | 7 |
| Vetting-queue threshold | P(planet) ≥ 0.9 |
| Further signals searched | 2 |

## Where things are

| Path | Contents |
|---|---|
| `cte/` | The science, with no web framework in it: cleaning, search, physics, vetting, pixels, networks, second stage, signal check, ingest, logging, verification |
| `engine/` | The Django app: models, views, forms, background jobs, commands |
| `templates/`, `static/` | Pages, one stylesheet, plot scripts |
| `models/` | The trained model |
| `docs/` | The paper and screenshots |
| `data/` | Everything generated or downloaded. Not in the repository |
