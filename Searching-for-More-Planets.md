# Searching for more planets

After the first signal is found, the engine looks for others on the same star. This is easy on a quiet star and
hard on one whose own brightness changes: rotation with spots, pulsation, or an eclipsing companion can all be
larger than a planet's transit and repeat on their own schedule.

## The loop

```
 take out what was just found ──► search again ──► look at the strongest few peaks
        ▲                                                │
        │                    ┌───────────────────────────┤
        │                    ▼                           ▼
        └── the star's own behaviour, or a          a further transit-like signal
            leftover: divide it out                      │
                                                         ▼
                                              classify it like the first
```

A transit that was found is **masked**: its samples are cut out. The star's own variability is **divided out**:
the curve is folded at that period, the average waveform is measured, and the curve is divided by it.

## Judging a peak

Each strong peak is put through these questions, in order. The first "yes" decides.

| Question | If yes |
|---|---|
| Is it below signal-to-noise 7.1, or seen fewer than twice? | Not significant |
| Is it no deeper than the dips this star shows at other phases of the same period? | The star's own wiggles |
| Is it a leftover of something already dealt with? | Residue |
| Does it last longer than any transit of this star could? | Slow variability |
| Does a smooth wave describe it as well as a narrow dip? | Smooth variability |
| Do its individual events disagree with each other? | Piled-up variability |
| Is its periodogram peak weak, with few transits? | Not prominent |
| None of the above | A further transit-like signal |

### "No deeper than the star's wiggles"

The usual signal-to-noise assumes each measurement's error is independent. On a variable star it is not: fold
the leftover wiggles at any period and you get "dips" all round the orbit. So the dip is compared with what the
same measurement gives at every other phase of that period. It must beat that scatter by a factor of 6.

### "A leftover of something already dealt with"

- Nearly the same period as a **transit** already found: the same signal again. Two bodies cannot share an orbit.
- Nearly the same period as the **star's variability**: only if the two have not slipped a full cycle apart over
  the observations. A planet can orbit in about the time its star turns.
- A whole multiple of a period already removed: only if dips also appear at the phases in between. A leftover of
  something repeating every 1 day shows up three times in a 3-day fold; a planet shows up once.

### "Its events disagree with each other"

A transit is the same depth every time. Folding a star's irregular variations can pile up a convincing dip from
a few deep events, while the other events show nothing or a brightening. The scatter of the single-event depths,
measured against their errors, separates the two cleanly:

| | Scatter (reduced χ²) |
|---|---|
| Planets injected into variable stars | 2 to 13 |
| False signals | 37 to 190 |

A signal above 15 is rejected.

## A second, closer look

If a variable star yields nothing more, its slower changes may be burying a short transit under dips many hours
long. The curve is then followed more closely (a 0.75-day filter in place of 1.5 days) and searched once more.
This sweep digs up more of the star's own behaviour too, so what it finds is kept only if the classifier calls it
a planet.

## Every further signal gets a verdict

A further signal is cut out from the others, detrended again stepping over its own transits, and put through the
same vetting and classifier as the first signal. The run page gives its planet / binary / noise probabilities.

## How it was tested

Planets are injected into real Kepler stars that are known to vary, at a strength that would be an easy
detection on a quiet star, and the full pipeline is run blind. The same stars are also run with nothing injected,
to count false signals. Three independent sets of 48 trials were used; the third was drawn only after the rules
above were fixed.

| | |
|---|---|
| Planets detectable in principle | 124 |
| Found | 122 |
| Found and also called a planet by the classifier | 103 |
| Stars, nothing injected | 105 |
| Given an extra signal | 2 |
| Given an extra signal the classifier calls a planet | 1 (P = 0.76: manual review, not the vetting queue) |

"Detectable in principle" means the transit, measured at its true period and time, stands at least 7.1 times
above what the star does at other phases.

## What still goes wrong

- **A planet at the noise limit.** One injected planet has a signal-to-noise of 9.5 against its star's own noise.
  The closer sweep finds it, but the classifier calls it a binary, so it is not reported.
- **A small planet on a spotted star.** A 137 ppm planet on a star whose rotation leaves dips many hours long. The
  first sweep cannot see it under those dips; the closer sweep's filter eats too much of the transit.
- **One false planet candidate.** A 28.5-day signal on one star, with consistent events, that nothing in NASA's
  tables matches. The classifier gives it 0.76. It may be spurious, or it may be real.

## Bugs this testing found

Testing on a fresh set of trials, rather than re-running the first, is what exposed these:

1. A planet at exactly three times a rotation period was discarded as a leftover of the rotation, at
   signal-to-noise 34.
2. After a strongly variable star's waveform was divided out, the baseline sat 4% above 1. The search measures
   dips from 1, so it saw almost nothing.
3. A planet with a period 2% from its star's rotation period was taken for the rotation.
