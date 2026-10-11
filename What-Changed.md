# What changed

A record of the larger changes, newest first, with what each one measured.

## Open for others to build on

- The trained model is in the repository and installs on first start. See [[The Trained Model]].
- MIT licence for code and model.
- `manage.py survey`: the blind pipeline over every star on disk, listing signals no NASA table contains.
- `manage.py variable_study`: the injection test on variable stars, so a change to the search can be measured.

## Further signals on variable stars

| Change | Effect |
|---|---|
| A planet at a whole multiple of a removed variability period is no longer discarded | Recovered a planet at signal-to-noise 34 |
| The baseline is restored before each search | The search was nearly blind on strongly variable stars |
| A planet near the star's own variability period is kept once the two periods have slipped apart | Recovered one planet |
| Signals whose events disagree with each other are rejected | Stars with a false extra signal: 4 → 2 of 80 |
| A closer second sweep, kept only if the classifier calls its find a planet | Recovered one planet |
| Every further signal is classified | Each has planet / binary / noise probabilities |

Detectable injected planets found: 80 → 84 of 85 on the first two trial sets; 122 of 124 across three.
See [[Searching for More Planets]].

## Speed

| Change | Effect |
|---|---|
| Period search: phase by subtracting whole turns instead of a modulo | 2.9 times faster, periodogram bit-for-bit identical |
| Ephemeris refinement: fold once per period, sorted running sums | 7 times faster, same period to 13 digits |

A quiet four-year Kepler star: 27 s → 15 s. A variable one: 60–140 s → 25–40 s.

## The map

- Each planet is drawn where it is on its orbit today: 4,205 of 6,432.
- Stars with no distance in the archive are placed from a Gaia parallax or a distance measured elsewhere: 28
  planets left off → 13.
- The tilt of each orbit to our line of sight is listed.

## Signal check

A new page: a verdict from a period, depth and duration alone, with a CSV upload and a JSON endpoint.
See [[Signal Check]].

## The classifier

| Change | AUC on the same 913 stars and 2015 labels |
|---|---|
| Small neural second stage on 13 measurements | 0.986 |
| Boosted trees on 53 measurements, six times the training stars | 0.991 |
| Pixel-level difference imaging added | 0.993 |

On all 1,515 held-out stars with updated labels: 0.997. See [[Results]].

Cases that changed with it:

| | Was | Now |
|---|---|---|
| Kepler-8 b, a confirmed planet | Manual review, 0.899 | Vetting queue, 0.987 |
| KOI-143.01, a known false positive | In the vetting queue | Called an eclipsing binary, 0.03 |
| WASP-12 b | 0.942, under its 0.95 bar | 0.988 |

## Things tried and dropped

Recorded because a negative result is still a result.

- **Five network training recipes and a wider network.** Final accuracy moved by less than 0.001.
- **Random forests, extremely randomised trees, averaging several learners.** All landed within 0.001 of the
  boosted trees.
- **Re-detrending a near-miss signal with its transits masked.** Raised false extra signals from 2 to 6 stars: the
  masking itself deepens whatever is there. A fair version, compared against the same treatment at empty phases,
  showed the near miss was not significant.
- **Lowering the significance bar for further signals from 6 to 5.** Caught one more planet and tripled the false
  planets.
- **Examining more peaks per pass.** No planet gained.
