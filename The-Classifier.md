# The classifier

Two stages. The first looks at the shape of the dip. The second weighs that against everything else that was
measured.

## Stage one: five neural networks

Each network has two branches, after AstroNet (Shallue & Vanderburg 2018):

```
 global view (201 bins, whole orbit)          local view (61 bins × 4 channels)
        │                                              │
  conv 16 ─ conv 16 ─ pool                      conv 24 ─ conv 24 ─ pool
  conv 32 ─ conv 32 ─ pool                      conv 48 ─ conv 48 ─ pool
  conv 64 ─ conv 64 ─ pool                             │
        └──────────────────┬───────────────────────────┘
                     dense 256 ─ dropout ─ dense 64 ─ 3 outputs
```

The local view has four channels, which is the main departure from AstroNet:

1. all transits stacked;
2. odd-numbered transits only;
3. even-numbered transits only;
4. the same window half an orbit later.

Channels 2 and 3 let the network see an odd/even difference; channel 4 lets it see a secondary eclipse. Both are
signs of an eclipsing binary.

**Why five.** Each network is trained on 30,000 simulated signals plus the real training stars, with a different
fifth of the real stars left out. The reported network output is the average of the five. The left-out fifths
are what makes stage two honest (below).

**How good is it alone?** AUC 0.973 on held-out stars. Useful, but it only sees shape, and shape is ambiguous:
among real Kepler signals deeper than 0.5%, false positives outnumber planets about seven to one.

## Stage two: boosted trees

Gradient-boosted decision trees take:

- the network's log-odds for planet and for binary;
- 57 measurements of the signal, the light curve and the star ([[Measurements]]).

and return the three probabilities a run reports.

Settings: scikit-learn `HistGradientBoostingClassifier`, 400 rounds, learning rate 0.05, at most 15 leaves per
tree, at least 20 samples per leaf, L2 penalty 1.0. Five copies with different random seeds are averaged.

**Why trees.** Each measurement matters only in combination with others: a deep dip is a planet only if
everything else is clean. Trees learn such combinations directly. They also accept a missing value as it is,
which matters because several measurements cannot be made for every star.

**Why the classes are weighted equally.** The training set has twice as many binaries as planets. Without
weighting, adding more binaries to the training set made the model more reluctant to say "planet". With equal
class weights the answer does not depend on how many of each happen to have been downloaded.

**How good is it?** AUC 0.997 on held-out stars. Taking the network's output away from stage two costs about
0.0003 AUC: the measurements carry the result, and the network is one more measurement among them.

## Keeping stage two honest

A network scores stars it was trained on with near-perfect confidence. If stage two were fitted on those scores
it would learn "the network is always right" and then fail on new stars, where the network is merely good.

So each training star is scored by the one network of the five that never saw it. Stage two is fitted on those
scores. At run time the five are averaged.

## Reading the output

- **P(planet) ≥ 0.9** → vetting queue. On held-out stars, 393 of 421 planets get there and 7 of 1,094 other
  signals do.
- **Planet most likely, but under 0.9** → manual review.
- **Otherwise** → false-positive suspect.

The run page shows both the network's own probabilities and the final ones, the folded views the network saw,
and an occlusion map of which part of the curve drove its answer.

A high probability means the signal looks like the planets in the training set. It is not a confirmation;
confirming a planet takes independent follow-up.
