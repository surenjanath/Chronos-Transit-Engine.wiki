# Results

All figures are on stars the classifier never saw in training. The
[paper](https://github.com/surenjanath/Chronos-Transit-Engine/blob/main/docs/paper.md) has the detail.

## Headline

| 1,515 held-out Kepler stars | | |
|---|---|---|
| AUC, planet against the rest | **0.997** | |
| NASA-confirmed planets called planets | 330 of 331 | **99.7%** |
| Other signals kept out of the vetting queue | 1,087 of 1,094 | **99.4%** |
| All labelled planets called planets | 411 of 421 | 97.6% |
| Planets sent straight to the vetting queue | 393 of 421 | 93.3% |
| Planet-or-not decision right | 1,489 of 1,515 | 98.3% |
| Three-class agreement | | 83% |

The networks alone: AUC 0.973, three-class agreement 78%.

## Why not 99% on every line

**All labelled planets, 97.6%.** Nine of the ten planets it does not call planets are candidates NASA has never
confirmed. The label may be wrong, not the model. On signals NASA has settled either way, the AUC is 0.999.

**Three-class agreement, 83%.** 228 of the 254 disagreements are between "binary" and "noise" for weak signals.
Both mean "not a planet", and the 2015 labels themselves are not reliable on that distinction.

## Has it stopped improving?

Yes, on this data.

**More data does not help.** Fitting on a share of the training stars:

| Share | AUC | Planet-or-not right |
|---|---|---|
| 12.5% | 0.991 | 96.5% |
| 25% | 0.994 | 97.2% |
| 50% | 0.9955 | 97.5% |
| 75% | 0.9959 | 97.6% |
| 100% | 0.9961 | 97.7% |

**A different model does not help.** Random forest 0.9952, extremely randomised trees 0.9949, averages of
several 0.9955, shallower trees 0.9958, three times the boosting rounds 0.9960, the model used 0.9961.

**A different network does not help.** Five training recipes and a wider architecture moved the final result by
less than 0.001.

## Where the accuracy came from

On the original 913 held-out stars, 2015 labels, for a like-for-like history:

| Version | AUC | Planets called | Kept out of queue | Planets queued |
|---|---|---|---|---|
| Small neural second stage, 13 measurements | 0.986 | 95.6% | 99.2% | 73.9% |
| Boosted trees, 53 measurements, more stars | 0.991 | 95.3% | 99.4% | 90.8% |
| Plus pixel-level check | 0.993 | 95.3% | 99.4% | 91.5% |

## Moving the line

| Call it a planet when P(planet) ≥ | Planets called | Non-planets called planets |
|---|---|---|
| 0.9 | 93.3% | 0.6% |
| 0.5 | 97.1% | 1.5% |
| 0.3 | 99.0% | 1.7% |
| 0.1 | 99.3% | 2.9% |

These are on held-out stars. In cross-validation on training stars a bar of 0.3 called 97.9% of planets and
0.05 called 98.9%, so the 99.0% above is partly luck of the draw.

## Finding the signal in the first place

The figures above start from a known period. In the **blind benchmark** the pipeline gets only the photometry.
On 90 held-out stars with the current classifier: all 30 planets called planets (25 straight to the queue), 2 of
60 other signals in the queue (one of them now a NASA candidate), planet-or-not right for 87 of 90, period found
exactly for 54 of 60 periodic signals.

**Injection and recovery.** Transits injected into real quiet stars are recovered 98% of the time at
signal-to-noise 10 or more, half the time at the 7.1 detection threshold, and 4% below 4.5. No classifier can
recover what the search does not find.

## Compared with others

AstroNet reported AUC 0.988 on its test set from the same label table. The numbers are not directly comparable:
its set includes every signal at any signal-to-noise with the 2015 labels; this one is restricted to detectable
signals, scores the strongest per star, and uses updated labels.
