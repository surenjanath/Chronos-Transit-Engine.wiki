# How it works

A run goes through the same stages every time. Each stage writes a record to the run's audit log, so you can see
exactly what was done to the data.

## 1. Ingest

A light curve comes from one of three places:

- **MAST**, by target name or id (TESS, Kepler or K2). The pipeline's own corrected flux (PDCSAP) is used. For K2,
  community light curves with the spacecraft's roll systematics removed (EVEREST, K2SFF) are preferred.
- **A CSV upload** with time and flux columns.
- **A simulated star** with a transit, binary, blend or pure noise injected.

The star's temperature, radius and mass are looked up from the archive when available; they are needed to turn a
dip into a planet size.

## 2. Clean

1. **Normalise.** Divide by the median so the star's brightness is 1.
2. **Remove glitches.** Points more than 5σ from a rolling median (101 samples wide) are dropped, repeated until
   nothing more is rejected. Cosmic-ray hits and momentum dumps go here.
3. **Detrend.** A Savitzky–Golay filter (third order, 1.5-day window by default) follows the star's slow changes,
   and the curve is divided by it. This is done twice: once to find the transit, then again with the transit
   masked, so the filter does not eat into the dip and make it shallower.

## 3. Search

**Box Least Squares** tries tens of thousands of periods (0.5 to 30 days by default) and transit lengths (1% to
10% of the orbit), and for each asks: if the curve is folded at this period, is there a box-shaped dip? The
result is a periodogram. Its strongest peak is the candidate, and the peak's height above the background
(the Signal Detection Efficiency, SDE) must be at least 7 for the run to continue as a detection.

Two corrections follow:

- **Aliases.** With years of data the trial grid is too coarse for long periods, and half or a quarter of the
  true period can win. The best peak and its simple multiples are re-examined on a fine local grid, and if only
  every second or third predicted transit is actually there, the period is doubled or tripled.
- **Ephemeris.** A trapezoid is fitted to refine the period, mid-transit time, depth and duration.

The search is split across CPU cores; the periodogram is bit-for-bit the same as the single-core result.

## 4. Fold

Every transit is stacked by folding the curve on the period. Two views are made:

- a **global view**: the whole orbit in 201 bins;
- a **local view**: just the transit, 61 bins, 2.5 transit durations each side.

## 5. Measure the body

From the depth δ and the star:

| Quantity | How |
|---|---|
| Planet radius | R_p = R★ √δ, then refined with a limb-darkened fit |
| Orbit size | Kepler's third law from the period and the star's mass |
| Transit duration expected | from the orbit size, the star's radius and the impact parameter |
| Equilibrium temperature | from the star's temperature and size and the orbit, for an assumed albedo of 0.3 |
| Insolation | starlight received relative to Earth |

The **limb-darkened fit** matters: a star is dimmer at its edge, which makes the middle of a transit deeper than
the simple formula assumes, so R★√δ overestimates the radius by a few percent. Both values are shown, with 1σ
errors on the fitted one.

## 6. Vet

Tests that astronomers use to catch impostors. Each can raise a flag on the run page:

| Test | What it catches |
|---|---|
| Odd/even depth | Two unequal stars eclipsing each other look like one planet at half the true period; alternate dips then differ in depth |
| Secondary eclipse | A dip half an orbit later means the companion gives off its own light: a star |
| Second dip at any phase | The same, for eccentric orbits where the second eclipse is not at the half-way point |
| V-shape | A grazing eclipse has no flat bottom |
| Radius | Bigger than about 2 Jupiters is not a planet |
| Duration | Too long or too short for a transit of this star |
| Centroid | If the star's image shifts during the dip, the dip is on a neighbour |
| Pixel difference image | Where on the detector the light was actually lost. See [[Pixel Level Check]] |

A secondary eclipse counts against a planet only if it is too deep for a planet to produce. Hot Jupiters such
as WASP-12 b have real, detectable occultations, and those are not held against them.

## 7. Classify

Five neural networks look at the folded views; boosted trees then combine their opinion with 57 measurements.
See [[The Classifier]].

The result is three probabilities and a disposition:

| Disposition | When |
|---|---|
| Vetting queue | Planet is the most likely class, no serious vetting flag, and P(planet) ≥ 0.9 |
| Manual review | Planet is the most likely class but P(planet) < 0.9 |
| False positive: eclipsing binary | Binary is the most likely class |
| Rejected: noise | Noise is the most likely class |
| False-positive suspect | Planet is the most likely class but a serious vetting flag was raised |
| No significant signal | The signal-to-noise is below 7.1 |

## 8. Look for more

The signal just found is removed and the search runs again, up to two more times by default. Each strong peak
is judged before it is reported:

- a leftover of something already found → removed, search again. A peak at a whole multiple of a period already
  removed is a leftover only if dips also appear at the phases in between; a planet dips once per orbit;
- the star's own variability (a smooth wave; a "dip" longer than any transit of this star could last; a dip no
  deeper than the star's wiggles at other phases) → divided out, search again;
- a "dip" whose individual events disagree with each other (a few deep ones, the rest nothing) → the star's
  irregular variations piled up by folding, not a transit;
- a further transit-like signal → reported.

So rotation or pulsation can neither use up the search budget nor hide a planet. If a variable star yields nothing
more, the search follows the curve more closely (a 0.75-day filter) and looks once more; what that second sweep
finds is kept only if the classifier calls it a planet. The run page lists every peak
examined and what was decided about it. Each further signal is then cut out from the others, detrended again, and put through the same vetting and
classifier as the first, so it carries its own verdict.

## 9. Record

Every stage's numbers go to a hash-chained JSONL audit log, the series to Parquet, and the headline results to
the database. See [[Audit Log and Verification]].

## How long it takes

A 27-day TESS sector takes a few seconds. A four-year Kepler star (60,000 measurements) takes about 15
seconds, and 25 to 40 on variable stars where step 8 makes several passes.
