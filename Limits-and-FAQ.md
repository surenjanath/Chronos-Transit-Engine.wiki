# Limits and FAQ

## Limits

**It is measured on Kepler only.** It runs on TESS and K2 light curves and gets well-known TESS planets right,
but its accuracy there has not been measured on a labelled set.

**It needs a detectable signal.** Recovery is 98% at signal-to-noise 10, half at 7.1, and close to nothing
below 4.5. Small planets on long orbits around noisy stars are missed by the search, before any classifier sees
them.

**Its labels are imperfect.** About a fifth of the "planets" it is scored against are unconfirmed candidates.

**Variable stars are harder.** When a star's own brightness changes are larger than the transit, 122 of 124
detectable injected planets are found and 103 are also called planets. With nothing injected, 2 of 105 stars get an
extra signal; the classifier calls one a binary and sends the other to manual review.

**The pixel check is a reduced one** and exists for Kepler only. See [[Pixel Level Check]].

**Periods are searched to 30 days by default.** Raise the limit in Settings for longer orbits; the search
takes longer.

**A probability is not a confirmation.**

## Limits cleared

| Was | Now |
|---|---|
| Kepler-8 b, a confirmed planet, sat in manual review at 0.899 | 0.987, in the vetting queue |
| KOI-143.01, a known false positive, reached the vetting queue | Called an eclipsing binary, P(planet) 0.03. It is a held-out star |
| WASP-12 b scored 0.942, under its 0.95 bar | 0.988 |
| The map drew orbits without planets on them | 4,205 planets are placed where they are today |
| On variable stars, 80 of 85 detectable injected planets were found, and 4 of 80 stars got a false extra signal | 84 of 85 on the same trials and 2 of 80, after two bugs were fixed and a check that a signal's events agree with each other was added |
| 28 planets were left off the map for lack of a distance | 15 of them are placed from a measured distance; 13 have none |
| Further signals were reported without a verdict | Each one goes through the full classifier and gets planet / binary / noise probabilities |
| A four-year Kepler star took 27 s when quiet and 60 to 140 s when variable | 15 s and 25 to 40 s on the same stars, with identical results |

## Questions

**Has it found a new planet?** No confirmed one. It called TCE 6851425-1 a planet against its 2015 "false
positive" label, and NASA now lists that signal as the confirmed planet Kepler-477 b. It has reported a handful
of further weak signals that no NASA table lists; most are on known binaries, where leftover stellar signal is
the likely cause.

**Why does a deep, clean-looking transit get a cautious score?** Among Kepler signals deeper than 0.5%, false
positives outnumber planets about seven to one. A deep dip has to be clean on every other test to score high.

**Why three classes, if "binary" and "noise" both mean "not a planet"?** They call for different follow-up: a
binary is a real astrophysical signal on some star; noise is not. But the two are hard to tell apart for weak
signals, which is why three-class agreement (83%) is far below the planet-or-not figure (98.3%).

**Why is the network alone so much worse than the whole?** It sees only the shape of the folded dip. The
measurements that settle most cases, such as where on the detector the light was lost, are not in that shape.

**Can I have the model?** It is in the repository, in `models/`. See [[The Trained Model]].

**Can I build on this?** Yes. Code and model are under the MIT licence.

**Can I use my own data?** Yes: upload a CSV of time and flux on the New analysis page.

**Can I check a candidate I only have numbers for?** Yes: [[Signal Check]].
