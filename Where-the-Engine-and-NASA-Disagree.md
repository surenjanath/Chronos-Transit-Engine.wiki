# Where the engine and NASA disagree

Could NASA have missed a planet, and has this engine found one? The short answer: **no new planet has been found
here.** What the engine has is a list of signals where its verdict differs from the label it was given, and what
happened to those signals afterwards is the interesting part.

## How the list was made

Every one of the 7,496 labelled Kepler stars was scored by a model that had not seen it: held-out stars by the
live model, training stars by a copy fitted without them ("out-of-fold"). The list is every signal labelled
*not a planet* that the engine nevertheless calls a planet with probability 0.9 or more. There are 52.

These are all signals NASA's own pipeline flagged in 2015. The engine is re-judging known signals here, not
finding new ones.

## 1. The engine said planet; NASA later agreed (18)

The 2015 label says false positive or noise. The engine was trained on that label and still called these
planets. NASA's current table now lists every one of them as a planet candidate.

| Star (KIC) | Period (days) | Depth (ppm) | Radius (R⊕) | 2015 label | P(planet) | Scored blind? |
|---|---|---|---|---|---|---|
| 8167504 | 7.7027 | 81 | 0.78 | NTP | 0.998 | out-of-fold |
| 9288237 | 7.4913 | 38 | 0.61 | AFP | 0.998 | out-of-fold |
| 9811915 | 1.9668 | 201 | 1.11 | NTP | 0.998 | held-out star |
| 8265218 | 12.8299 | 1484 | 3.76 | AFP | 0.997 | out-of-fold |
| 8396288 | 8.5852 | 1894 | 3.56 | AFP | 0.997 | out-of-fold |
| 5878506 | 11.7687 | 258 | 1.07 | NTP | 0.996 | out-of-fold |
| 11559304 | 12.9284 | 284 | 0.63 | NTP | 0.995 | out-of-fold |
| 7833305 | 8.3122 | 71 | 1.43 | AFP | 0.994 | held-out star |
| 8953278 | 23.5992 | 236 | 1.03 | NTP | 0.992 | out-of-fold |
| 12253474 | 6.423 | 248 | 1.62 | AFP | 0.991 | out-of-fold |
| 5087223 | 5.6224 | 458 | 1.19 | NTP | 0.991 | out-of-fold |
| 10848097 | 15.9473 | 193 | 1.4 | NTP | 0.983 | out-of-fold |
| 5021432 | 14.0565 | 67 | 0.96 | NTP | 0.982 | out-of-fold |
| 2307199 | 13.4472 | 1343 | 3.83 | AFP | 0.967 | out-of-fold |
| 5257082 | 10.0853 | 228 | 1.68 | AFP | 0.958 | out-of-fold |
| 10751908 | 4.4854 | 145 | 0.91 | NTP | 0.934 | out-of-fold |
| 9419020 | 2.4017 | 218 | 0.61 | AFP | 0.909 | held-out star |
| 11904734 | 12.6817 | 5842 | 5.33 | AFP | 0.902 | out-of-fold |

Two more cases of the same kind, found earlier:

- **TCE 6851425-1**, labelled a false positive in 2015, is listed today as the confirmed planet **Kepler-477 b**.
- **KIC 6933567**, a 4.5412-day signal labelled a false positive, is the confirmed planet **Kepler-1301 b**
  (period 9.0823 days) picked up at exactly half its period.

This is the strongest evidence that the classifier has learned what a planet looks like and not merely the
labels: where it overrules a 2015 label, later work has repeatedly come down on its side.

## 2. The engine says planet; NASA says false positive (32)

| Star (KIC) | Period (days) | Depth (ppm) | Radius (R⊕) | 2015 label | P(planet) | Scored blind? |
|---|---|---|---|---|---|---|
| 5283542 | 5.9758 | 954 | 3.11 | AFP | 0.999 | out-of-fold |
| 11081512 | 15.7392 | 280 | 1.29 | AFP | 0.999 | out-of-fold |
| 2446113 | 6.7172 | 376 | 3.91 | AFP | 0.998 | out-of-fold |
| 6666233 | 0.5124 | 300 | 1.04 | PC | 0.998 | out-of-fold |
| 8379021 | 11.5249 | 522 | 2.02 | PC | 0.998 | out-of-fold |
| 3761319 | 16.2482 | 404 | 1.84 | AFP | 0.997 | out-of-fold |
| 3642741 | 7.2584 | 3810 | 5.6 | PC | 0.995 | out-of-fold |
| 10514429 | 20.7195 | 308 | 2.48 | AFP | 0.994 | out-of-fold |
| 9595686 | 3.1082 | 1533 | 3.29 | AFP | 0.992 | out-of-fold |
| 4356621 | 1.7317 | 54 | 1.0 | AFP | 0.990 | out-of-fold |
| 5524881 | 7.1955 | 207 | 1.76 | AFP | 0.988 | out-of-fold |
| 9390655 | 9.5497 | 672 | 1.42 | AFP | 0.987 | held-out star |
| 3533469 | 10.215 | 280 | 1.62 | PC | 0.986 | out-of-fold |
| 6707908 | 2.4661 | 640 | 2.24 | PC | 0.985 | out-of-fold |
| 11869052 | 20.546 | 198 | 1.97 | AFP | 0.981 | out-of-fold |
| 4680772 | 26.1903 | 59 | 1.12 | AFP | 0.981 | out-of-fold |
| 8869680 | 7.0338 | 135 | 1.63 | AFP | 0.981 | held-out star |
| 7661065 | 4.1503 | 584 | 2.04 | PC | 0.978 | held-out star |
| 7767559 | 4.4094 | 13270 | 11.11 | PC | 0.970 | out-of-fold |
| 5709906 | 3.3916 | 31 | 0.52 | PC | 0.969 | out-of-fold |
| 3945802 | 24.216 | 270 | 1.46 | AFP | 0.968 | out-of-fold |
| 11760959 | 3.4702 | 1028 | 2.35 | PC | 0.968 | out-of-fold |
| 3764411 | 4.4159 | 218 | 2.02 | NTP | 0.966 | out-of-fold |
| 6752502 | 4.3052 | 11100 | 10.45 | AFP | 0.964 | out-of-fold |
| 4067336 | 10.1274 | 1006 | 3.76 | PC | 0.962 | out-of-fold |
| 9536692 | 26.6354 | 1426 | 6.16 | AFP | 0.953 | out-of-fold |
| 10514430 | 20.7194 | 222 | 2.81 | AFP | 0.952 | held-out star |
| 7124026 | 15.7456 | 167 | 1.43 | AFP | 0.943 | out-of-fold |
| 7032421 | 20.5584 | 614 | 2.17 | PC | 0.941 | out-of-fold |
| 6696462 | 3.4038 | 770 | 3.27 | PC | 0.940 | out-of-fold |
| 9581498 | 10.5488 | 118 | 1.1 | NTP | 0.937 | out-of-fold |
| 6199056 | 1.169 | 116 | 1.58 | PC | 0.909 | out-of-fold |

Most of these are probably the engine's mistakes, not NASA's. NASA's dispositions use evidence this engine has
only in reduced form or not at all: full difference imaging against a catalogue of neighbouring stars,
ground-based follow-up, and the pattern of the same period appearing on nearby stars. One pair in the table shows
the problem: KIC 10514429 and KIC 10514430 are neighbours with the same 20.719-day period. One star's eclipses
are leaking into the other's pixels, and the engine does not check for that.

They are still the right place to look for a planet rejected in error. A signal here with a small radius, a clean
light curve and a "centroid offset" flag from a crowded field is worth a second look by someone with the pixel
data.

## 3. Signals NASA does not list at all

| Star (KIC) | Period | What it is | Verdict |
|---|---|---|---|
| 7827152 | 11.0053 days | Flagged by the Kepler pipeline in 2015 and labelled noise; never made an Object of Interest | P(planet) 0.95 out-of-fold, but in the six quarters this engine holds its signal-to-noise is 5.8 and it does not stand out against the star's own noise. Not convincing |
| 7908893 | 28.46 days | Found by this engine's own search for further signals; in no NASA table | P(planet) 0.76. Its individual events are uneven, one of them a brightening. Probably the star |
| Kepler-1772 | 28.35 days | A 47 ppm dip found by this engine's search on a confirmed planet host | Signal-to-noise 7.6, barely above the minimum. A candidate worth a second look, nothing more |

None of these is a discovery. Confirming a planet takes independent follow-up: a second instrument, a mass from
radial velocities, or statistical validation that rules out every false-positive scenario.

## Could NASA have missed planets? Yes

New planets are still being found in archival Kepler data, years after the mission ended. They turn up in three
places:

1. **Signals labelled false positive that are not.** Group 2 above is this engine's list of suspects.
2. **Signals too weak for the pipeline's threshold.** The Kepler pipeline required a detection statistic of 7.1.
   Small planets on long orbits fall under it.
3. **Stars the pipeline handled badly.** Strongly variable stars, where a transit hides under the star's own
   changes. This engine's [[Searching for More Planets|search for further signals]] is aimed at exactly this, and
   testing shows it finds 122 of 124 planets injected into such stars.

So far that search has been run on a few hundred stars. `python manage.py survey` runs it on every star on disk,
classifies each signal, compares it with NASA's tables, and writes what is left to `data/survey_unlisted.csv`.
That is the honest way to look for a missed planet with this engine.

## How much of NASA's data this is

A small part. The engine holds light curves for 7,496 Kepler stars: those where NASA's pipeline flagged a signal
and the Kepler team labelled it. Kepler observed about 200,000 stars. A planet missed outright, on a star where
nothing was ever flagged, would be among the others, and none of that data is here.

Anyone with more disk and time can go further: `build_kepler_dataset` downloads more stars, and `survey` picks up
where it stopped.

## Blind survey of 3,242 stars (11 October 2026)

`manage.py survey` ran the whole pipeline blind on 3,242 of the 7,496 Kepler stars on disk (it was stopped there; it resumes where it stopped). Every signal was compared with NASA's Objects of Interest and with all four Kepler detection lists (Q1–Q12, Q1–Q16, DR24, DR25), at the same period, at the usual aliases, and at whole fractions of longer periods (the search stops at 30 days, so a 30-day-plus planet turns up at period / n).

| | Count |
|---|---|
| Stars surveyed | 3,242 |
| Signals found | 4,065 |
| In no NASA table | 458 |
| Of those, called a planet | 56 |
| Of those, P(planet) ≥ 0.9 | 21 |

**Read this before the list.** With nothing injected, the engine reports a spurious further signal on about 2 of every 105 variable stars. Across 3,242 stars that is dozens of false extras expected, the same order as the 56 found. So no entry here is established by being on the list; each one has to stand on its own inspection.

Signals that pass a first triage (host has a confirmed planet or candidate, single events agree with each other, period not a simple ratio of a catalogued one):

| Star | NASA lists | Signal | Depth | S/N | Event χ² | P(planet) |
|---|---|---|---|---|---|---|
| Kepler-783 (KIC 10337517) | 4.293 d, 7.054 d | 11.1459 d | 67 ppm | 8.2 | 1.18 | 0.978 |
| Kepler-1210 (KIC 10863608) | 8.071 d | 3.6192 d | 126 ppm | 7.2 | 0.97 | 0.992 |
| KOI-396 (KIC 4252322) | 14.592 d | 5.8198 d | 41 ppm | 7.5 | 1.41 | 0.983 |
| KOI-437 (KIC 11824222) | 15.841 d | 8.3152 d | 143 ppm | 9.1 | 5.89 | 0.985 |
| Kepler-1310 (KIC 5513012) | 0.679 d | 24.9039 d | 112 ppm | 7.5 | 4.15 | 0.955 |

Only Kepler-783 has been looked at further. With the two known planets' transits removed (`manage.py isolate_signal`), the 11.146-day signal becomes the strongest in the light curve: S/N 13.7, 76 ± 9 ppm in the folded data, the same depth in odd and even transits (97 ± 17 and 63 ± 16 ppm) and in the two halves of the mission (89 ± 16 and 69 ± 16 ppm). The pixel-level check shows no significant shift, but it has little power at this depth: the confirmed planet b, equally shallow, gives an equally noisy answer. Figure: `docs/figures/kepler-783-signal.png`. It is a candidate signal, not a planet.

Set aside in triage: signals on stars whose catalogued object is a false positive, signals with uneven events (χ² above 10), a signal on Kepler-3 (a heavily spotted star), one 3% from a confirmed planet's period on Kepler-1804, and ones near 5/3 or 1/8 of a catalogued period.
