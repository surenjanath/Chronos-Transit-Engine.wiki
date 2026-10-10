# Signal check

`/check/` in the app. For when you have numbers but no light curve: a row from a catalogue, a table in a paper,
a candidate someone mentioned.

## What you enter

| | | |
|---|---|---|
| **Needed** | Orbital period (days), transit depth (ppm), transit duration (hours) | |
| Optional | Signal-to-noise, number of transits | How well it was seen |
| Optional | Star's temperature, radius, mass | Turns the depth into a size |
| Optional | Odd/even depth difference (σ), secondary eclipse significance (σ) and depth (ppm), centroid shift (σ) | The measurements that separate planets from binaries best |

## What you get

- The probability it is a planet, an eclipsing binary, or noise.
- Warnings in plain words: the body would be larger than any planet; the secondary eclipse is too deep; the dip
  lasts too long for this star; the image moves during the dip.
- What each optional input did: the probability with it, minus the probability with it left blank.
- The size and orbit the numbers imply.

## How it works

It is a separate, simpler model from the main classifier: boosted trees on 17 quantities derived from the
inputs. It is fitted on the same Kepler training stars, using what the pipeline measured on their light curves.

The trick that lets you leave fields blank: during fitting, each training example is also shown three more
times with optional inputs removed at random. So a blank field is something the model has seen thousands of
times, not an error to be patched over.

## How far to trust it

Measured on the same 1,515 held-out stars as the main classifier:

| Inputs given | Planet-or-not right | AUC |
|---|---|---|
| All twelve | 95.6% | 0.989 |
| No vetting measurements | 90.2% | 0.967 |
| Period, depth, duration and the star | 90.5% | 0.967 |
| Period, depth and duration only | 87.3% | 0.947 |

The full analysis of the light curve scores 98.3% and 0.997. The signal check is a first look.

It has seen Kepler signals only: periods under about two years, detections above signal-to-noise 10, Sun-like
and cooler stars. A deep dip gets a cautious answer because, among Kepler's deep signals, binaries outnumber
planets several to one.

## Many at once

Upload a CSV with one signal per row and get it back with a verdict and three probabilities per row. Column
names can be the app's own (`period_days`, `depth_ppm`, `duration_hours`, `snr`, `n_transits`, `t_eff_k`,
`r_star_solar`, `m_star_solar`, `odd_even_sigma`, `secondary_sigma`, `secondary_depth_ppm`, `centroid_sigma`) or
NASA's (`koi_period`, `koi_depth`, `koi_duration`, `koi_model_snr`, `koi_steff`, `koi_srad`, `koi_smass`, and
the `tce_` equivalents). A table exported from the NASA Exoplanet Archive works as it is. Rows that cannot be
scored come back with the reason.

## From a script

```
GET /check/score.json?period_days=12.3&depth_ppm=420&duration_hours=3.9&r_star_solar=0.95&m_star_solar=0.93
```

returns the probabilities, the verdict, the warnings and the derived physics as JSON.
