# Measurements

Everything stage two of [[The Classifier]] looks at, besides the networks' opinion. Anything that cannot be
measured is left missing rather than filled with a guess.

## Core vetting (13)

| Measurement | What it tells |
|---|---|
| Depth (log) | Deep dips are more often stars |
| V-shape | 0 for a flat-bottomed box, 1 for a V. Grazing binaries are V-shaped |
| Odd/even difference (σ) | Alternate dips of different depth: two unequal stars |
| Secondary eclipse (σ), counted only if at least 5% of the transit depth | A companion that shines |
| Secondary depth / transit depth | Planets: at most a few percent |
| Signal-to-noise (log) | How secure the detection is |
| Centroid shift (σ) | The image moves during the dip |
| Centroid: implied distance of the source (pixels) | How far away the true source is |
| Radius beyond 2 Jupiter radii | Physically too big for a planet. Being a giant is not counted against it, only being too big |
| Duration / expected duration | Wrong star, or wrong star size |
| Model shift: margin above the false-alarm level | A second dip anywhere in the orbit |
| Model shift: second dip / transit depth | Its relative size |
| Model shift: albedo needed (log) | Above 1 means no planet could reflect that much: it is self-luminous |

## The signal and the star (9)

Period, duration, duration as a fraction of the orbit, number of transits, out-of-transit scatter; the star's
temperature, radius, mass and density. These set the context: the same dip means different things on a red
dwarf and on a subgiant.

## Brightness changes in step with the orbit (7)

A close stellar companion distorts its star into an egg shape, reflects light, and is beamed towards and away
from us. All of these make the brightness vary smoothly with the orbit, outside the transit.

- Amplitude at the orbital period and at half of it, in σ
- The sine and cosine parts separately (reflection, beaming and ellipsoidal distortion have different phases)
- Both amplitudes relative to the transit depth

Measured on the curve before detrending, with a gentle filter (three periods wide), because ordinary detrending
would remove exactly this.

## Does the depth stay the same? (5)

- **Season to season.** Kepler rolled 90° every quarter, so a star fell on four different detectors a year. If
  some of the dip comes from a neighbour, the share caught in the aperture changes with the roll, and so does
  the depth. Largest seasonal deviation in σ, and the seasonal range relative to the depth.
- **Quarter to quarter**: χ² of the depths.
- **Transit to transit**: χ² of the individual depths.
- **Share of the strongest single event.** If one event carries the detection, it is probably a glitch.

## A closer look at the second dip (9)

Raw secondary significance and ratio; model-shift significance of the strongest second dip, of the third, and of
the strongest brightening; the red-noise factor; how far the second dip sits from the half-way point; raw
ratio and albedo; odd/even difference relative to the depth.

## Centroid, raw (3)

Significance, implied separation and offset in millipixels from the light-curve file's centroid columns, without
the thresholds applied in the core set.

## Shape (6)

- Asymmetry between ingress and egress
- Level of the wings just outside the dip
- Fitted depth against the median depth in the core
- Ingress as a fraction of the half-duration (short for a small planet, long for a grazing star)
- Deepest point of the local view in σ
- Signal-to-noise per transit

## Pixels (4)

Offset between where the light was lost and where the star is, its significance, distance of the brightest
difference pixel from the star, and the number of quarters measured. See [[Pixel Level Check]].

## Which ones matter most

Removing the networks' output costs about 0.0003 AUC. Adding the 40 measurements beyond the core set, with
boosted trees in place of a small neural network, took AUC from 0.986 to 0.991 on the same stars and labels,
and raised the share of planets confident enough for the vetting queue from 74% to 91%. The pixel measurements
added a further 0.002 AUC.
