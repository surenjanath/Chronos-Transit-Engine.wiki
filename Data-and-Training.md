# Data and training

## The labelled signals

The Kepler DR24 table of Threshold Crossing Events (quarters 1 to 17), with the labels the Kepler Science Office
gave them in 2015:

| Label | Meaning | Class here |
|---|---|---|
| PC | Planet candidate | Planet |
| AFP | Astrophysical false positive (eclipsing binary, neighbour's eclipse) | Binary |
| NTP | Non-transiting phenomenon (variability, instrument) | Noise |

These are the labels AstroNet was trained and scored on. Planets and binaries are used when they are detectable:
an expected signal-to-noise of at least 10 in six quarters.

## Bringing the labels up to date

A 2015 "planet candidate" may since have been confirmed, or shown to be a binary. Each signal is matched to
NASA's current KOI table by star and by period (within 0.2%):

- now **CONFIRMED** → planet;
- now **FALSE POSITIVE** → binary, or noise if NASA flags it "not transit-like";
- still an unresolved **CANDIDATE** → keeps its 2015 label.

125 labels changed. One example: TCE 6851425-1 was labelled a false positive in 2015; the engine kept calling it
a planet; NASA lists it today as the confirmed planet Kepler-477 b.

## Photometry

Long-cadence light curves for all seventeen quarters, about four years and 16 quarters per star on average. A
quarter the archive fails to answer for is asked for again, never recorded as "not observed". Pixel files for
quarters 3 to 10.

## Training stars and held-out stars

A star is **held out** if its Kepler catalogue number is divisible by 5. The split is by star, so no star is on
both sides, and it never changes between versions.

| | Stars | Planet | Binary | Noise |
|---|---|---|---|---|
| Training | 5,981 | 1,650 | 3,114 | 1,217 |
| Held out | 1,515 | 421 | 806 | 288 |

## Getting more out of each training star

- **Every labelled signal on the star**, not just the strongest. Stronger signals are masked first.
- **Three sub-records.** Each star is also seen through three independent stretches of the mission, as if it had
  been observed for less time. This teaches the model what a weaker detection of the same thing looks like.

That gives 37,850 real training examples. Held-out stars are scored once: whole record, strongest signal.

## Simulated signals

30,000 simulated planets, binaries, blends and noise are mixed in for the networks, and a few hundred simulated
giant planets and binaries for stage two. Simulation fills gaps the real data leaves, such as giant planets,
which are rare among Kepler's.

## How choices were made

Every choice (which learner, which settings, which measurements, how to weight classes) was made by five-fold
cross-validation over the **training** stars, with folds assigned by star. The held-out stars were used only to
report the result. Experiments that made things worse were kept in the record; see [[Results]].

## Training it yourself

```bash
python manage.py build_kepler_dataset --per-class 1500   # photometry from MAST: many hours, tens of GB
python manage.py train_model                              # five networks, then stage two
python manage.py train_signal_check                       # the parameters-only model
```

A new model is activated only if it meets the acceptance floor (AUC 0.96, PR-AUC 0.88); otherwise it is
quarantined and the old one stays.
